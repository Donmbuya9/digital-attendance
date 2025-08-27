# Event and Attendance Management System Documentation

## Overview

The Event and Attendance Management System is the core component of the Digital Attendance System, orchestrating the creation, management, and real-time monitoring of attendance events. It integrates venues, groups, and time management to provide comprehensive attendance tracking with location-based verification and time-sensitive code validation.

## System Architecture

### Backend Components

#### Event Entity (`Event.java`)
```java
@Entity
@Table(name = "events")
public class Event {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(nullable = false, length = 100)
    private String title;

    @Column(length = 255)
    private String description;

    @Column(nullable = false)
    private Instant startTime;

    @Column(nullable = false)
    private Instant endTime;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "venue_id", nullable = false)
    private Venue venue;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "group_id", nullable = false)
    private Group group;

    @OneToMany(mappedBy = "event", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<AttendanceRecord> attendanceRecords = new ArrayList<>();
}
```

#### Attendance Record Entity (`AttendanceRecord.java`)
```java
@Entity
@Table(name = "attendance_records")
public class AttendanceRecord {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "event_id", nullable = false)
    private Event event;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private AttendanceStatus status; // PENDING, PRESENT, LATE, ABSENT

    @Column(name = "marked_at")
    private Instant markedAt;
}
```

#### Attendance Status Enum
```java
public enum AttendanceStatus {
    PENDING,  // Not yet marked
    PRESENT,  // Successfully marked attendance
    LATE,     // Marked after start time
    ABSENT    // Did not mark attendance
}
```

### Event Management Service

#### Core Event Operations (`EventService.java`)
```java
@Service
@RequiredArgsConstructor
public class EventService {
    private final EventRepository eventRepository;
    private final VenueRepository venueRepository;
    private final GroupRepository groupRepository;
    private final AttendanceRecordRepository attendanceRecordRepository;
    private final UserRepository userRepository;
    private final AttendanceCodeManager attendanceCodeManager;

    @Transactional
    public EventResponseDto createEvent(EventRequestDto requestDto) {
        Venue venue = venueRepository.findById(requestDto.getVenueId())
                .orElseThrow(() -> new EntityNotFoundException("Venue not found"));
        Group group = groupRepository.findById(requestDto.getGroupId())
                .orElseThrow(() -> new EntityNotFoundException("Group not found"));

        Event event = Event.builder()
                .title(requestDto.getTitle())
                .description(requestDto.getDescription())
                .venue(venue)
                .group(group)
                .startTime(requestDto.getStartTime())
                .endTime(requestDto.getEndTime())
                .build();

        Event savedEvent = eventRepository.save(event);
        return mapToEventResponseDto(savedEvent);
    }
}
```

### Attendance Code Management

#### Attendance Code Manager (`AttendanceCodeManager.java`)
```java
@Component
public class AttendanceCodeManager {
    private final Map<UUID, ActiveCode> activeCodes = new ConcurrentHashMap<>();
    private static final long CODE_VALIDITY_DURATION = 90_000; // 90 seconds

    public record ActiveCode(String code, Instant expiresAt) {}

    public ActiveCode generateCode(UUID eventId) {
        String code = generateRandomCode();
        Instant expiresAt = Instant.now().plusMillis(CODE_VALIDITY_DURATION);
        ActiveCode activeCode = new ActiveCode(code, expiresAt);
        
        activeCodes.put(eventId, activeCode);
        
        // Schedule cleanup
        CompletableFuture.delayedExecutor(CODE_VALIDITY_DURATION, TimeUnit.MILLISECONDS)
                .execute(() -> activeCodes.remove(eventId));
        
        return activeCode;
    }

    public boolean validateCode(UUID eventId, String providedCode) {
        ActiveCode activeCode = activeCodes.get(eventId);
        if (activeCode == null) {
            return false;
        }
        
        if (Instant.now().isAfter(activeCode.expiresAt())) {
            activeCodes.remove(eventId);
            return false;
        }
        
        return activeCode.code().equals(providedCode);
    }

    private String generateRandomCode() {
        // Generate 6-character alphanumeric code
        return RandomStringUtils.randomAlphanumeric(6).toUpperCase();
    }
}
```

### Attendance Tracking Service

#### Start Attendance Process
```java
public StartAttendanceResponse startAttendance(UUID eventId) {
    Event event = eventRepository.findById(eventId)
            .orElseThrow(() -> new EntityNotFoundException("Event not found"));
    
    Instant now = Instant.now();
    if (now.isBefore(event.getStartTime()) || now.isAfter(event.getEndTime())) {
        throw new IllegalStateException("Event is not currently active.");
    }
    
    AttendanceCodeManager.ActiveCode activeCode = attendanceCodeManager.generateCode(eventId);
    
    return StartAttendanceResponse.builder()
            .attendanceCode(activeCode.code())
            .expiresAt(activeCode.expiresAt())
            .build();
}
```

#### Mark Attendance Process
```java
@Transactional
public void markAttendance(UUID eventId, MarkAttendanceRequest request, Principal principal) {
    String userEmail = principal.getName();
    User user = userRepository.findByEmail(userEmail)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));
    Event event = eventRepository.findById(eventId)
            .orElseThrow(() -> new EntityNotFoundException("Event not found"));

    // Validate attendance code
    if (!attendanceCodeManager.validateCode(eventId, request.getAttendanceCode())) {
        throw new IllegalStateException("Invalid or expired attendance code.");
    }

    // Validate location
    Venue venue = event.getVenue();
    double distance = calculateDistanceInMeters(
            request.getLatitude(), request.getLongitude(),
            venue.getLatitude(), venue.getLongitude()
    );

    if (distance > venue.getRadius()) {
        throw new IllegalStateException("You are outside the allowed radius for this venue.");
    }

    // Check for existing attendance
    AttendanceRecord record = attendanceRecordRepository.findByEventIdAndUserId(eventId, user.getId())
            .orElse(AttendanceRecord.builder().event(event).user(user).build());

    if (record.getStatus() == AttendanceStatus.PRESENT) {
        throw new IllegalStateException("Attendance has already been marked for this event.");
    }

    // Determine attendance status based on timing
    Instant now = Instant.now();
    AttendanceStatus status = now.isAfter(event.getStartTime()) ? 
            AttendanceStatus.LATE : AttendanceStatus.PRESENT;

    record.setStatus(status);
    record.setMarkedAt(now);
    attendanceRecordRepository.save(record);
}
```

#### Location Validation Algorithm
```java
private double calculateDistanceInMeters(double lat1, double lon1, double lat2, double lon2) {
    final int R = 6371; // Earth's radius in kilometers

    double latDistance = Math.toRadians(lat2 - lat1);
    double lonDistance = Math.toRadians(lon2 - lon1);
    
    double a = Math.sin(latDistance / 2) * Math.sin(latDistance / 2)
            + Math.cos(Math.toRadians(lat1)) * Math.cos(Math.toRadians(lat2))
            * Math.sin(lonDistance / 2) * Math.sin(lonDistance / 2);
    
    double c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    double distance = R * c * 1000; // Convert to meters
    
    return distance;
}
```

## Frontend Components

### Live Attendance Monitoring (`app/(admin)/live-attendance/page.jsx`)

#### Real-Time Event Monitoring
```javascript
export default function LiveAttendancePage() {
  const [events, setEvents] = useState([]);
  const [selectedEvent, setSelectedEvent] = useState(null);
  const [eventDetails, setEventDetails] = useState(null);
  const [attendanceCode, setAttendanceCode] = useState(null);
  const [isPolling, setIsPolling] = useState(false);
  const [currentTime, setCurrentTime] = useState(new Date());

  // Real-time event polling
  useEffect(() => {
    if (isPolling && selectedEvent) {
      const interval = setInterval(() => {
        fetchEventDetails();
      }, 5000); // Poll every 5 seconds
      return () => clearInterval(interval);
    }
  }, [isPolling, selectedEvent, fetchEventDetails]);

  const handleStartAttendance = async () => {
    if (!selectedEvent) return;
    
    try {
      const data = await attendanceService.startAttendance(selectedEvent.id);
      setAttendanceCode(data.attendanceCode);
      setIsCodeDialogOpen(true);
      setIsPolling(true);
    } catch (err) {
      setError(err.response?.data?.message || "Failed to start attendance session.");
    }
  };
}
```

#### Attendance Statistics Display
```javascript
const getStatistics = () => {
  if (!eventDetails || !eventDetails.attendees) {
    return { totalExpected: 0, present: 0, late: 0, absent: 0 };
  }

  const attendees = eventDetails.attendees;
  const totalExpected = attendees.length;
  const present = attendees.filter(att => att.status === 'PRESENT').length;
  const late = attendees.filter(att => att.status === 'LATE').length;
  const absent = attendees.filter(att => att.status === 'ABSENT' || att.status === 'PENDING').length;

  return { totalExpected, present, late, absent };
};

// Statistics cards display
<div className="grid grid-cols-1 md:grid-cols-4 gap-6 mb-8">
  <Card>
    <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
      <CardTitle className="text-sm font-medium">Total Expected</CardTitle>
      <Users className="h-4 w-4 text-muted-foreground" />
    </CardHeader>
    <CardContent>
      <div className="text-2xl font-bold">{totalExpected}</div>
      <p className="text-xs text-muted-foreground">Registered attendees</p>
    </CardContent>
  </Card>
  
  <Card>
    <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
      <CardTitle className="text-sm font-medium">Present</CardTitle>
      <CheckCircle className="h-4 w-4 text-green-600" />
    </CardHeader>
    <CardContent>
      <div className="text-2xl font-bold text-green-600">{present}</div>
      <p className="text-xs text-muted-foreground">
        {totalExpected > 0 ? Math.round((present / totalExpected) * 100) : 0}% attendance rate
      </p>
    </CardContent>
  </Card>
</div>
```

### Attendee Event Interface (`app/(attendee)/my-events/page.jsx`)

#### Event Discovery and Display
```javascript
export default function MyEventsPage() {
  const [myEvents, setMyEvents] = useState([]);
  const [markedEvents, setMarkedEvents] = useState(() => {
    if (typeof window !== 'undefined') {
      const saved = localStorage.getItem('markedEvents');
      return saved ? new Set(JSON.parse(saved)) : new Set();
    }
    return new Set();
  });

  const fetchMyEvents = async () => {
    try {
      const data = await attendanceService.getMyEvents();
      setMyEvents(data);
    } catch (err) {
      setError('Failed to load events. Please try again later.');
    } finally {
      setIsLoading(false);
    }
  };

  const isEventActive = (event) => {
    const now = new Date();
    const startTime = new Date(event.startTime);
    // Event is "active" 15 minutes before it starts
    return now > new Date(startTime.getTime() - 15 * 60000);
  };
}
```

#### Location-Based Attendance Marking
```javascript
const openAttendanceDialog = (eventId) => {
  const event = myEvents.find(e => e.id === eventId);
  setSelectedEventId(eventId);
  setSelectedEvent(event);
  setIsDialogOpen(true);
  setLocationStatus('checking');
  
  // Get user location immediately when dialog opens
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(
      (position) => {
        const { latitude, longitude } = position.coords;
        setUserLocation({ latitude, longitude });
        
        // Check if user is in range
        if (event?.venue?.latitude && event?.venue?.longitude && event?.venue?.radius) {
          const distance = calculateDistance(
            latitude, longitude,
            event.venue.latitude, event.venue.longitude
          );
          
          if (distance <= event.venue.radius) {
            setLocationStatus('in-range');
          } else {
            setLocationStatus('out-of-range');
          }
        } else {
          setLocationStatus('location-detected');
        }
      },
      (error) => {
        setLocationStatus('error');
        setDialogError('Could not get your location. Please enable location services.');
      },
      {
        enableHighAccuracy: true,
        timeout: 10000,
        maximumAge: 60000
      }
    );
  }
};
```

#### Attendance Submission Process
```javascript
const handleSubmitAttendance = async (e) => {
  e.preventDefault();
  if (!selectedEventId || !userLocation) {
    setDialogError('Location is required for attendance marking.');
    return;
  }
  
  setIsSubmitting(true);
  setDialogError('');

  try {
    await attendanceService.markAttendance(
      selectedEventId,
      code,
      userLocation.latitude,
      userLocation.longitude
    );
    
    // Mark event as completed locally
    setMarkedEvents(prev => {
      const newSet = new Set([...prev, selectedEventId]);
      localStorage.setItem('markedEvents', JSON.stringify([...newSet]));
      return newSet;
    });
    
    setSuccessMessage('Attendance marked successfully!');
    await fetchMyEvents(); // Refresh events list
    
    // Close dialog and reset form
    setIsDialogOpen(false);
    setCode('');
    setSelectedEventId(null);
    setUserLocation(null);
    setLocationStatus('checking');
    
  } catch (err) {
    setDialogError(err.response?.data?.message || "Failed to mark attendance.");
  } finally {
    setIsSubmitting(false);
  }
};
```

## Integration Patterns

### Event-Venue Integration

#### Venue Validation in Event Creation
```java
@Transactional
public EventResponseDto createEvent(EventRequestDto requestDto) {
    Venue venue = venueRepository.findById(requestDto.getVenueId())
            .orElseThrow(() -> new EntityNotFoundException("Venue not found"));
    Group group = groupRepository.findById(requestDto.getGroupId())
            .orElseThrow(() -> new EntityNotFoundException("Group not found"));

    Event event = Event.builder()
            .title(requestDto.getTitle())
            .description(requestDto.getDescription())
            .venue(venue)
            .group(group)
            .startTime(requestDto.getStartTime())
            .endTime(requestDto.getEndTime())
            .build();

    return mapToEventResponseDto(eventRepository.save(event));
}
```

#### Location Verification Integration
```java
private double calculateDistanceInMeters(double lat1, double lon1, double lat2, double lon2) {
    // Haversine formula implementation
    final int R = 6371; // Earth's radius in kilometers
    
    double latDistance = Math.toRadians(lat2 - lat1);
    double lonDistance = Math.toRadians(lon2 - lon1);
    
    double a = Math.sin(latDistance / 2) * Math.sin(latDistance / 2)
            + Math.cos(Math.toRadians(lat1)) * Math.cos(Math.toRadians(lat2))
            * Math.sin(lonDistance / 2) * Math.sin(lonDistance / 2);
    
    double c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    return R * c * 1000; // Convert to meters
}
```

### Event-Group Integration

#### Automatic Attendance Record Creation
```java
@Transactional(readOnly = true)
public EventDetailDto getEventWithAttendance(UUID eventId) {
    Event event = eventRepository.findById(eventId)
            .orElseThrow(() -> new EntityNotFoundException("Event not found"));

    Map<UUID, AttendanceRecord> recordsByUserId = event.getAttendanceRecords().stream()
            .collect(Collectors.toMap(ar -> ar.getUser().getId(), ar -> ar));

    List<AttendeeStatusDto> attendees = event.getGroup().getMembers().stream()
            .map(GroupMember::getUser)
            .map(user -> {
                AttendanceRecord record = recordsByUserId.get(user.getId());
                return AttendeeStatusDto.builder()
                        .id(user.getId())
                        .firstName(user.getFirstName())
                        .lastName(user.getLastName())
                        .email(user.getEmail())
                        .status(record != null ? record.getStatus() : AttendanceStatus.PENDING)
                        .markedAt(record != null ? record.getMarkedAt() : null)
                        .build();
            }).toList();

    return EventDetailDto.builder()
            .id(event.getId())
            .title(event.getTitle())
            .description(event.getDescription())
            .startTime(event.getStartTime())
            .endTime(event.getEndTime())
            .venue(mapToVenueDto(event.getVenue()))
            .group(mapToGroupInfo(event.getGroup()))
            .attendees(attendees)
            .build();
}
```

### Real-Time Communication Patterns

#### Backend Event Status Updates
```java
@GetMapping("/events/{eventId}")
@PreAuthorize("hasRole('ADMINISTRATOR')")
public ResponseEntity<EventDetailDto> getEventDetails(@PathVariable UUID eventId) {
    return ResponseEntity.ok(eventService.getEventWithAttendance(eventId));
}
```

#### Frontend Real-Time Polling
```javascript
// Polling effect for live updates
useEffect(() => {
  if (isPolling && selectedEvent) {
    const interval = setInterval(() => {
      fetchEventDetails();
    }, 5000); // Poll every 5 seconds
    return () => clearInterval(interval);
  }
}, [isPolling, selectedEvent, fetchEventDetails]);

const fetchEventDetails = useCallback(async () => {
  if (!selectedEvent) return;
  
  try {
    const response = await apiClient.get(`/events/${selectedEvent.id}`);
    setEventDetails(response.data);
  } catch (err) {
    console.error("Failed to fetch event details:", err);
    setError("Could not load event details.");
  }
}, [selectedEvent]);
```

## Security and Validation

### Input Validation

#### Event Creation Validation
```java
@Valid
@PostMapping("/events")
@PreAuthorize("hasRole('ADMINISTRATOR')")
public ResponseEntity<EventResponseDto> createEvent(@RequestBody @Valid EventRequestDto requestDto) {
    return new ResponseEntity<>(eventService.createEvent(requestDto), HttpStatus.CREATED);
}
```

#### Attendance Request Validation
```java
@PostMapping("/events/{eventId}/attendance/mark")
@PreAuthorize("hasRole('ATTENDEE')")
public ResponseEntity<Void> markAttendance(
        @PathVariable UUID eventId,
        @RequestBody @Valid MarkAttendanceRequest request,
        Principal principal) {
    eventService.markAttendance(eventId, request, principal);
    return ResponseEntity.ok().build();
}
```

### Business Logic Validation

#### Time Window Validation
```java
public StartAttendanceResponse startAttendance(UUID eventId) {
    Event event = eventRepository.findById(eventId)
            .orElseThrow(() -> new EntityNotFoundException("Event not found"));
    
    Instant now = Instant.now();
    if (now.isBefore(event.getStartTime()) || now.isAfter(event.getEndTime())) {
        throw new IllegalStateException("Event is not currently active.");
    }
    
    // Generate attendance code only for active events
    AttendanceCodeManager.ActiveCode activeCode = attendanceCodeManager.generateCode(eventId);
    
    return StartAttendanceResponse.builder()
            .attendanceCode(activeCode.code())
            .expiresAt(activeCode.expiresAt())
            .build();
}
```

#### Duplicate Attendance Prevention
```java
if (record.getStatus() == AttendanceStatus.PRESENT) {
    throw new IllegalStateException("Attendance has already been marked for this event.");
}
```

### Location Security

#### Venue Boundary Validation
```java
if (distance > venue.getRadius()) {
    throw new IllegalStateException("You are outside the allowed radius for this venue.");
}
```

#### Frontend Location Validation
```javascript
const calculateDistance = (lat1, lon1, lat2, lon2) => {
  const R = 6371; // Earth's radius in kilometers
  const dLat = (lat2 - lat1) * Math.PI / 180;
  const dLon = (lon2 - lon1) * Math.PI / 180;
  const a = Math.sin(dLat/2) * Math.sin(dLat/2) +
    Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
    Math.sin(dLon/2) * Math.sin(dLon/2);
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
  return R * c * 1000; // Distance in meters
};
```

## Performance Optimization

### Database Optimization

#### Efficient Queries with JPA
```java
@EntityGraph(attributePaths = {"venue", "group", "attendanceRecords"})
@Query("SELECT e FROM Event e WHERE e.id = :eventId")
Optional<Event> findByIdWithDetails(@Param("eventId") UUID eventId);
```

#### Lazy Loading Strategy
```java
@OneToMany(mappedBy = "event", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
private List<AttendanceRecord> attendanceRecords = new ArrayList<>();
```

### Frontend Performance

#### Memoization for Calculations
```javascript
const { totalExpected, present, late, absent } = useMemo(() => {
  if (!eventDetails || !eventDetails.attendees) {
    return { totalExpected: 0, present: 0, late: 0, absent: 0 };
  }

  const attendees = eventDetails.attendees;
  const totalExpected = attendees.length;
  const present = attendees.filter(att => att.status === 'PRESENT').length;
  const late = attendees.filter(att => att.status === 'LATE').length;
  const absent = attendees.filter(att => att.status === 'ABSENT' || att.status === 'PENDING').length;

  return { totalExpected, present, late, absent };
}, [eventDetails]);
```

#### Optimized Re-renders
```javascript
const fetchEventDetails = useCallback(async () => {
  if (!selectedEvent) return;
  
  try {
    const response = await apiClient.get(`/events/${selectedEvent.id}`);
    setEventDetails(response.data);
  } catch (err) {
    setError("Could not load event details.");
  }
}, [selectedEvent]);
```

## Error Handling and Edge Cases

### Backend Error Management

#### Comprehensive Error Handling
```java
@ControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleEntityNotFound(EntityNotFoundException ex) {
        ErrorResponse error = ErrorResponse.builder()
                .timestamp(Instant.now())
                .status(404)
                .error("Not Found")
                .message(ex.getMessage())
                .build();
        return ResponseEntity.status(404).body(error);
    }

    @ExceptionHandler(IllegalStateException.class)
    public ResponseEntity<ErrorResponse> handleIllegalState(IllegalStateException ex) {
        ErrorResponse error = ErrorResponse.builder()
                .timestamp(Instant.now())
                .status(400)
                .error("Bad Request")
                .message(ex.getMessage())
                .build();
        return ResponseEntity.badRequest().body(error);
    }
}
```

### Frontend Error Handling

#### Graceful Error Display
```javascript
{error && (
  <Alert variant="destructive">
    <AlertTitle>Error</AlertTitle>
    <AlertDescription>{error}</AlertDescription>
  </Alert>
)}

{locationStatus === 'error' && (
  <Alert variant="destructive">
    <AlertDescription>❌ Could not detect your location. Please enable location services.</AlertDescription>
  </Alert>
)}

{locationStatus === 'out-of-range' && (
  <Alert variant="destructive">
    <AlertDescription>⚠️ You are outside the venue range. Move closer to mark attendance.</AlertDescription>
  </Alert>
)}
```

## Future Enhancements

### Real-Time Communication
1. **WebSocket Integration**: Replace polling with real-time updates
2. **Push Notifications**: Notify attendees of event start/end
3. **Live Event Chat**: Communication during events

### Advanced Analytics
1. **Attendance Patterns**: Historical analysis and trends
2. **Predictive Analytics**: Forecast attendance rates
3. **Reporting Dashboard**: Comprehensive analytics interface

### Enhanced Functionality
1. **Recurring Events**: Support for repeating events
2. **Event Templates**: Reusable event configurations
3. **Multi-Session Events**: Events with multiple attendance checkpoints
4. **QR Code Integration**: Alternative to alphanumeric codes
5. **Offline Attendance**: Support for offline attendance marking

### Mobile Optimization
1. **Progressive Web App**: Enhanced mobile experience
2. **Native Mobile App**: Dedicated mobile applications
3. **Beacon Integration**: Bluetooth-based proximity detection
4. **NFC Integration**: Near-field communication for check-ins

The Event and Attendance Management System provides the core functionality of the Digital Attendance System, seamlessly integrating location verification, time management, and real-time monitoring to deliver accurate and secure attendance tracking capabilities.
