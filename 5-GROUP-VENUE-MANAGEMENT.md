# Group and Venue Management System Documentation

## Overview

The Group and Venue Management System provides the foundational infrastructure for organizing users and defining physical locations within the Digital Attendance System. This system enables administrators to create logical groupings of attendees and establish geographically-bound venues where events can take place, forming the essential building blocks for comprehensive attendance tracking.

## System Architecture

### Backend Components

#### Venue Management System

##### Venue Entity (`Venue.java`)
```java
@Entity
@Table(name = "venues")
public class Venue {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(nullable = false, unique = true, length = 100)
    private String name;

    @Column(nullable = false, precision = 10, scale = 8)
    private Double latitude;

    @Column(nullable = false, precision = 11, scale = 8)
    private Double longitude;

    @Column(nullable = false)
    private Integer radius; // Attendance validation radius in meters

    @OneToMany(mappedBy = "venue", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<Event> events = new ArrayList<>();
}
```

**Key Features:**
- **Unique Naming**: Prevents duplicate venue names
- **High-Precision Coordinates**: 8-decimal precision for accurate location tracking
- **Configurable Radius**: Flexible geofencing boundaries
- **Event Relationships**: One-to-many relationship with events

##### Venue Service (`VenueService.java`)
```java
@Service
@RequiredArgsConstructor
public class VenueService {
    private final VenueRepository venueRepository;

    public VenueDto createVenue(VenueDto venueDto) {
        // Check for duplicate names
        if (venueRepository.findByName(venueDto.getName()).isPresent()) {
            throw new IllegalStateException("Venue with name '" + venueDto.getName() + "' already exists.");
        }

        Venue venue = Venue.builder()
                .name(venueDto.getName())
                .latitude(venueDto.getLatitude())
                .longitude(venueDto.getLongitude())
                .radius(venueDto.getRadius())
                .build();

        Venue savedVenue = venueRepository.save(venue);
        return mapToDto(savedVenue);
    }

    public List<VenueDto> getAllVenues() {
        return venueRepository.findAll().stream()
                .map(this::mapToDto)
                .collect(Collectors.toList());
    }

    public VenueDto getVenueById(UUID id) {
        Venue venue = venueRepository.findById(id)
                .orElseThrow(() -> new EntityNotFoundException("Venue not found with id: " + id));
        return mapToDto(venue);
    }

    public VenueDto updateVenue(UUID id, VenueDto venueDto) {
        Venue existingVenue = venueRepository.findById(id)
                .orElseThrow(() -> new EntityNotFoundException("Venue not found with id: " + id));

        existingVenue.setName(venueDto.getName());
        existingVenue.setLatitude(venueDto.getLatitude());
        existingVenue.setLongitude(venueDto.getLongitude());
        existingVenue.setRadius(venueDto.getRadius());

        Venue updatedVenue = venueRepository.save(existingVenue);
        return mapToDto(updatedVenue);
    }

    public void deleteVenue(UUID id) {
        if (!venueRepository.existsById(id)) {
            throw new EntityNotFoundException("Venue not found with id: " + id);
        }
        venueRepository.deleteById(id);
    }
}
```

#### Group Management System

##### Group Entity (`Group.java`)
```java
@Entity
@Table(name = "groups")
public class Group {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(nullable = false, unique = true, length = 100)
    private String name;

    @Column(length = 255)
    private String description;

    @OneToMany(mappedBy = "group", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    private List<GroupMember> members = new ArrayList<>();

    @OneToMany(mappedBy = "group", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<Event> events = new ArrayList<>();
}
```

##### Group Member Entity (`GroupMember.java`)
```java
@Entity
@Table(name = "group_members")
public class GroupMember {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "group_id", nullable = false)
    private Group group;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;

    @Column(name = "joined_at", nullable = false)
    private Instant joinedAt = Instant.now();
}
```

**Design Principles:**
- **Many-to-Many Relationship**: Users can belong to multiple groups
- **Join Table Entity**: Explicit GroupMember entity for additional metadata
- **Cascade Operations**: Proper cascade rules for data integrity
- **Unique Constraints**: Prevent duplicate group names

##### Group Service (`GroupService.java`)
```java
@Service
@RequiredArgsConstructor
public class GroupService {
    private final GroupRepository groupRepository;
    private final UserRepository userRepository;
    private final GroupMemberRepository groupMemberRepository;

    public GroupDto createGroup(GroupDto groupDto) {
        groupRepository.findByName(groupDto.getName()).ifPresent(g -> {
            throw new IllegalStateException("Group with name '" + groupDto.getName() + "' already exists.");
        });
        
        Group group = Group.builder()
                .name(groupDto.getName())
                .description(groupDto.getDescription())
                .build();
        
        Group savedGroup = groupRepository.save(group);
        return mapToGroupDto(savedGroup);
    }

    @Transactional(readOnly = true)
    public GroupDetailDto getGroupWithMembers(UUID groupId) {
        Group group = groupRepository.findById(groupId)
                .orElseThrow(() -> new EntityNotFoundException("Group not found with id: " + groupId));

        List<MemberDto> members = group.getMembers().stream()
                .map(groupMember -> mapToMemberDto(groupMember.getUser()))
                .collect(Collectors.toList());

        return GroupDetailDto.builder()
                .id(group.getId())
                .name(group.getName())
                .description(group.getDescription())
                .members(members)
                .build();
    }

    public void addMemberToGroup(UUID groupId, UUID userId) {
        if (groupMemberRepository.existsByGroupIdAndUserId(groupId, userId)) {
            throw new IllegalStateException("User is already a member of this group.");
        }
        
        Group group = groupRepository.findById(groupId)
                .orElseThrow(() -> new EntityNotFoundException("Group not found with id: " + groupId));
        User user = userRepository.findById(userId)
                .orElseThrow(() -> new EntityNotFoundException("User not found with id: " + userId));

        GroupMember membership = GroupMember.builder()
                .group(group)
                .user(user)
                .build();
        
        groupMemberRepository.save(membership);
    }

    @Transactional
    public void removeMemberFromGroup(UUID groupId, UUID userId) {
        GroupMember membership = groupMemberRepository.findByGroupIdAndUserId(groupId, userId)
                .orElseThrow(() -> new EntityNotFoundException("Membership not found for the given group and user."));
        groupMemberRepository.delete(membership);
    }
}
```

### Frontend Components

#### Venue Management Interface (`app/(admin)/venues/page.jsx`)

##### Venue Creation and Management
```javascript
export default function VenuesPage() {
  const [venues, setVenues] = useState([]);
  const [isCreateDialogOpen, setIsCreateDialogOpen] = useState(false);
  const [formData, setFormData] = useState({
    name: '',
    latitude: '',
    longitude: '',
    radius: ''
  });

  const fetchVenues = async () => {
    try {
      const response = await apiClient.get('/venues');
      setVenues(response.data);
    } catch (error) {
      console.error('Failed to fetch venues:', error);
    }
  };

  const handleCreateVenue = async (e) => {
    e.preventDefault();
    try {
      await apiClient.post('/venues', {
        name: formData.name,
        latitude: parseFloat(formData.latitude),
        longitude: parseFloat(formData.longitude),
        radius: parseInt(formData.radius)
      });
      
      setIsCreateDialogOpen(false);
      setFormData({ name: '', latitude: '', longitude: '', radius: '' });
      fetchVenues(); // Refresh venues list
    } catch (error) {
      console.error('Failed to create venue:', error);
    }
  };

  useEffect(() => {
    fetchVenues();
  }, []);
}
```

##### Location Input Interface
```javascript
// Venue form with location input
<form onSubmit={handleCreateVenue}>
  <div className="grid gap-4 py-4">
    <div className="grid gap-2">
      <Label htmlFor="name">Venue Name</Label>
      <Input
        id="name"
        value={formData.name}
        onChange={(e) => setFormData(prev => ({ ...prev, name: e.target.value }))}
        required
      />
    </div>
    
    <div className="grid grid-cols-2 gap-2">
      <div className="grid gap-2">
        <Label htmlFor="latitude">Latitude</Label>
        <Input
          id="latitude"
          type="number"
          step="any"
          value={formData.latitude}
          onChange={(e) => setFormData(prev => ({ ...prev, latitude: e.target.value }))}
          placeholder="e.g., -26.2041"
          required
        />
      </div>
      <div className="grid gap-2">
        <Label htmlFor="longitude">Longitude</Label>
        <Input
          id="longitude"
          type="number"
          step="any"
          value={formData.longitude}
          onChange={(e) => setFormData(prev => ({ ...prev, longitude: e.target.value }))}
          placeholder="e.g., 28.0473"
          required
        />
      </div>
    </div>
    
    <div className="grid gap-2">
      <Label htmlFor="radius">Radius (meters)</Label>
      <Input
        id="radius"
        type="number"
        value={formData.radius}
        onChange={(e) => setFormData(prev => ({ ...prev, radius: e.target.value }))}
        placeholder="e.g., 100"
        required
      />
    </div>
  </div>
  
  <DialogFooter>
    <Button type="button" variant="outline" onClick={() => setIsCreateDialogOpen(false)}>
      Cancel
    </Button>
    <Button type="submit">Create Venue</Button>
  </DialogFooter>
</form>
```

#### Group Management Interface (`app/(admin)/groups/page.jsx`)

##### Group Creation and Management
```javascript
export default function GroupsPage() {
  const [groups, setGroups] = useState([]);
  const [selectedGroup, setSelectedGroup] = useState(null);
  const [groupMembers, setGroupMembers] = useState([]);
  const [allUsers, setAllUsers] = useState([]);
  const [availableUsers, setAvailableUsers] = useState([]);
  const [newGroupForm, setNewGroupForm] = useState({ name: '', description: '' });

  const fetchGroups = async () => {
    try {
      const response = await apiClient.get("/groups");
      setGroups(response.data);
    } catch (error) {
      console.error("Failed to fetch groups:", error);
    }
  };

  const fetchAllUsers = async () => {
    try {
      const response = await apiClient.get("/users");
      setAllUsers(response.data);
    } catch (error) {
      console.error("Failed to fetch users:", error);
    }
  };

  const fetchGroupMembers = async (groupId) => {
    try {
      const response = await apiClient.get(`/groups/${groupId}`);
      setGroupMembers(response.data.members || []);
      
      // Calculate available users (users not in this group)
      const memberIds = (response.data.members || []).map(member => member.id);
      const available = allUsers.filter(user => !memberIds.includes(user.id));
      setAvailableUsers(available);
    } catch (error) {
      console.error("Failed to fetch group members:", error);
    }
  };

  const handleCreateGroup = async (e) => {
    e.preventDefault();
    try {
      await apiClient.post("/groups", newGroupForm);
      setNewGroupForm({ name: '', description: '' });
      fetchGroups(); // Refresh groups list
    } catch (error) {
      console.error("Failed to create group:", error);
    }
  };
}
```

##### Dynamic Member Management
```javascript
// Add member to group
const handleAddMember = async (user) => {
  try {
    await apiClient.post(`/groups/${selectedGroup.id}/members`, { userId: user.id });
    await fetchGroupMembers(selectedGroup.id); // Refresh members
    setIsAddMemberDialogOpen(false);
  } catch (error) {
    console.error("Failed to add member:", error);
  }
};

// Remove member from group
const handleRemoveMember = async (member) => {
  setMemberToRemove(member);
  setIsDeleteDialogOpen(true);
};

const confirmRemoveMember = async () => {
  try {
    await apiClient.delete(`/groups/${selectedGroup.id}/members/${memberToRemove.id}`);
    await fetchGroupMembers(selectedGroup.id); // Refresh members
    setIsDeleteDialogOpen(false);
    setMemberToRemove(null);
  } catch (error) {
    console.error("Failed to remove member:", error);
  }
};

// Member search and selection interface
<Command>
  <CommandInput placeholder="Search users..." />
  <CommandList>
    <CommandEmpty>No users found.</CommandEmpty>
    <CommandGroup>
      {availableUsers.map((user) => (
        <CommandItem
          key={user.id}
          onSelect={() => handleAddMember(user)}
          className="cursor-pointer"
        >
          <div className="flex flex-col">
            <span className="font-medium">{user.firstName} {user.lastName}</span>
            <span className="text-sm text-gray-500">{user.email}</span>
          </div>
        </CommandItem>
      ))}
    </CommandGroup>
  </CommandList>
</Command>
```

## Integration Patterns

### Venue-Event Integration

#### Event Creation with Venue Validation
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
            .venue(venue) // Venue integration
            .group(group) // Group integration
            .startTime(requestDto.getStartTime())
            .endTime(requestDto.getEndTime())
            .build();

    Event savedEvent = eventRepository.save(event);
    return mapToEventResponseDto(savedEvent);
}
```

#### Venue Data in Event Responses
```java
private EventResponseDto mapToEventResponseDto(Event event) {
    VenueDto venueDto = VenueDto.builder()
            .id(event.getVenue().getId())
            .name(event.getVenue().getName())
            .latitude(event.getVenue().getLatitude())
            .longitude(event.getVenue().getLongitude())
            .radius(event.getVenue().getRadius())
            .build();

    EventResponseDto.GroupInfo groupInfo = EventResponseDto.GroupInfo.builder()
            .id(event.getGroup().getId())
            .name(event.getGroup().getName())
            .build();

    return EventResponseDto.builder()
            .id(event.getId())
            .title(event.getTitle())
            .description(event.getDescription())
            .startTime(event.getStartTime())
            .endTime(event.getEndTime())
            .venue(venueDto)
            .group(groupInfo)
            .build();
}
```

### Group-Attendance Integration

#### Automatic Attendee Discovery
```java
@Transactional(readOnly = true)
public EventDetailDto getEventWithAttendance(UUID eventId) {
    Event event = eventRepository.findById(eventId)
            .orElseThrow(() -> new EntityNotFoundException("Event not found"));

    // Get existing attendance records
    Map<UUID, AttendanceRecord> recordsByUserId = event.getAttendanceRecords().stream()
            .collect(Collectors.toMap(ar -> ar.getUser().getId(), ar -> ar));

    // Create attendee status for all group members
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

#### User Event Discovery
```java
@Transactional(readOnly = true)
public List<EventResponseDto> getEventsForUser(Principal principal) {
    String userEmail = principal.getName();
    User user = userRepository.findByEmail(userEmail)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));

    // Find all events where user is a group member
    return eventRepository.findByGroupMembersUser(user).stream()
            .map(this::mapToEventResponseDto)
            .collect(Collectors.toList());
}
```

### Location-Based Validation Integration

#### Distance Calculation in Attendance Marking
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

    // Venue-based location validation
    Venue venue = event.getVenue();
    double distance = calculateDistanceInMeters(
            request.getLatitude(), request.getLongitude(),
            venue.getLatitude(), venue.getLongitude()
    );

    System.out.println("User Coordinates: " + request.getLatitude() + ", " + request.getLongitude());
    System.out.println("Venue Coordinates: " + venue.getLatitude() + ", " + venue.getLongitude());
    System.out.println("Calculated Distance: " + distance + " meters");
    System.out.println("Venue Radius: " + venue.getRadius() + " meters");

    if (distance > venue.getRadius()) {
        throw new IllegalStateException("You are outside the allowed radius for this venue.");
    }

    // Proceed with attendance marking...
}
```

#### Frontend Location Validation
```javascript
// In attendee event marking
const openAttendanceDialog = (eventId) => {
  const event = myEvents.find(e => e.id === eventId);
  setSelectedEventId(eventId);
  setSelectedEvent(event);
  setIsDialogOpen(true);
  setLocationStatus('checking');
  
  // Get user location and validate against venue
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(
      (position) => {
        const { latitude, longitude } = position.coords;
        setUserLocation({ latitude, longitude });
        
        // Check if user is in range using venue data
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
          // If venue coordinates aren't available, just show location detected
          setLocationStatus('location-detected');
        }
      },
      (error) => {
        setLocationStatus('error');
        setDialogError('Could not get your location. Please enable location services.');
      }
    );
  }
};
```

## Data Flow Patterns

### Venue Management Flow

#### 1. Venue Creation Process
```mermaid
sequenceDiagram
    participant Admin as Administrator
    participant Frontend as Frontend App
    participant Backend as Backend API
    participant DB as Database

    Admin->>Frontend: Fill venue form (name, coordinates, radius)
    Frontend->>Backend: POST /api/v1/venues
    Backend->>DB: Check name uniqueness
    Backend->>DB: Save venue
    Backend->>Frontend: Return created venue DTO
    Frontend->>Admin: Display success message
    Frontend->>Backend: GET /api/v1/venues (refresh list)
    Backend->>Frontend: Return updated venue list
```

#### 2. Venue Selection in Event Creation
```mermaid
sequenceDiagram
    participant Admin as Administrator
    participant Frontend as Frontend App
    participant Backend as Backend API

    Admin->>Frontend: Create new event
    Frontend->>Backend: GET /api/v1/venues
    Backend->>Frontend: Return available venues
    Frontend->>Admin: Display venue dropdown
    Admin->>Frontend: Select venue
    Frontend->>Frontend: Store venue ID for event creation
```

### Group Management Flow

#### 1. Group and Member Management
```mermaid
sequenceDiagram
    participant Admin as Administrator
    participant Frontend as Frontend App
    participant Backend as Backend API
    participant DB as Database

    Admin->>Frontend: Create group
    Frontend->>Backend: POST /api/v1/groups
    Backend->>DB: Save group
    Backend->>Frontend: Return group DTO
    
    Admin->>Frontend: Select group
    Frontend->>Backend: GET /api/v1/groups/{id}
    Backend->>DB: Load group with members
    Backend->>Frontend: Return group detail DTO
    
    Admin->>Frontend: Add member
    Frontend->>Backend: POST /api/v1/groups/{id}/members
    Backend->>DB: Create group membership
    Backend->>Frontend: Confirm addition
    Frontend->>Backend: Refresh group details
```

#### 2. Event-Group Association
```mermaid
sequenceDiagram
    participant Admin as Administrator
    participant EventService as Event Service
    participant GroupService as Group Service
    participant DB as Database

    Admin->>EventService: Create event with group ID
    EventService->>GroupService: Validate group exists
    GroupService->>DB: Query group
    GroupService->>EventService: Confirm group valid
    EventService->>DB: Create event with group association
    EventService->>EventService: Auto-create attendance records for group members
```

## Security and Access Control

### Backend Security Implementation

#### Role-Based Controller Security
```java
@RestController
@RequestMapping("/api/v1/venues")
@RequiredArgsConstructor
@PreAuthorize("hasRole('ADMINISTRATOR')")
public class VenueController {
    private final VenueService venueService;

    @PostMapping
    public ResponseEntity<VenueDto> createVenue(@RequestBody VenueDto venueDto) {
        VenueDto createdVenue = venueService.createVenue(venueDto);
        return new ResponseEntity<>(createdVenue, HttpStatus.CREATED);
    }

    @GetMapping
    public ResponseEntity<List<VenueDto>> getAllVenues() {
        List<VenueDto> venues = venueService.getAllVenues();
        return ResponseEntity.ok(venues);
    }

    @DeleteMapping("/{venueId}")
    public ResponseEntity<Void> deleteVenue(@PathVariable UUID venueId) {
        venueService.deleteVenue(venueId);
        return ResponseEntity.noContent().build();
    }
}
```

```java
@RestController
@RequestMapping("/api/v1/groups")
@RequiredArgsConstructor
@PreAuthorize("hasRole('ADMINISTRATOR')")
public class GroupController {
    private final GroupService groupService;

    @PostMapping
    public ResponseEntity<GroupDto> createGroup(@RequestBody GroupDto groupDto) {
        return new ResponseEntity<>(groupService.createGroup(groupDto), HttpStatus.CREATED);
    }

    @PostMapping("/{groupId}/members")
    public ResponseEntity<Void> addMember(@PathVariable UUID groupId, @RequestBody AddMemberRequest request) {
        groupService.addMemberToGroup(groupId, request.getUserId());
        return ResponseEntity.ok().build();
    }

    @DeleteMapping("/{groupId}/members/{userId}")
    public ResponseEntity<Void> removeMember(@PathVariable UUID groupId, @PathVariable UUID userId) {
        groupService.removeMemberFromGroup(groupId, userId);
        return ResponseEntity.noContent().build();
    }
}
```

### Frontend Access Control

#### Admin-Only Route Protection
```javascript
// Admin layout enforces administrator access
function AdminLayoutContent({ children }) {
  const { user } = useAuth();

  if (user && user.role !== "ADMINISTRATOR") {
    return (
      <div className="flex items-center justify-center min-h-screen bg-gray-100">
        <div className="bg-white p-8 rounded-lg shadow-md max-w-md w-full text-center">
          <h1 className="text-2xl font-bold text-red-600 mb-4">Access Denied</h1>
          <p className="text-gray-600 mb-6">
            You need administrator privileges to access this area.
          </p>
        </div>
      </div>
    );
  }

  return (
    <SidebarProvider>
      {/* Admin interface */}
    </SidebarProvider>
  );
}
```

#### Feature-Based Access Control
```javascript
// Only administrators can see venue and group management
const navigation = [
  { name: "Admin Dashboard", href: "/admin-dashboard", icon: Home },
  { name: "Users", href: "/users", icon: Users },
  { name: "Venues", href: "/venues", icon: MapPin },      // Admin only
  { name: "Groups", href: "/groups", icon: UserCheck },    // Admin only
  { name: "Events", href: "/events", icon: Calendar },     // Admin only
  { name: "Live Attendance", href: "/live-attendance", icon: Activity },
];
```

## Validation and Error Handling

### Input Validation

#### Backend Validation
```java
// Venue creation validation
public VenueDto createVenue(VenueDto venueDto) {
    // Name uniqueness validation
    if (venueRepository.findByName(venueDto.getName()).isPresent()) {
        throw new IllegalStateException("Venue with name '" + venueDto.getName() + "' already exists.");
    }

    // Coordinate validation
    if (venueDto.getLatitude() < -90 || venueDto.getLatitude() > 90) {
        throw new IllegalArgumentException("Latitude must be between -90 and 90");
    }
    
    if (venueDto.getLongitude() < -180 || venueDto.getLongitude() > 180) {
        throw new IllegalArgumentException("Longitude must be between -180 and 180");
    }

    // Radius validation
    if (venueDto.getRadius() <= 0) {
        throw new IllegalArgumentException("Radius must be positive");
    }

    // Create venue...
}

// Group member validation
public void addMemberToGroup(UUID groupId, UUID userId) {
    if (groupMemberRepository.existsByGroupIdAndUserId(groupId, userId)) {
        throw new IllegalStateException("User is already a member of this group.");
    }
    
    Group group = groupRepository.findById(groupId)
            .orElseThrow(() -> new EntityNotFoundException("Group not found with id: " + groupId));
    User user = userRepository.findById(userId)
            .orElseThrow(() -> new EntityNotFoundException("User not found with id: " + userId));

    // Add member...
}
```

#### Frontend Validation
```javascript
// Venue form validation
const handleCreateVenue = async (e) => {
  e.preventDefault();
  
  // Client-side validation
  const lat = parseFloat(formData.latitude);
  const lng = parseFloat(formData.longitude);
  const radius = parseInt(formData.radius);
  
  if (isNaN(lat) || lat < -90 || lat > 90) {
    setError('Latitude must be between -90 and 90');
    return;
  }
  
  if (isNaN(lng) || lng < -180 || lng > 180) {
    setError('Longitude must be between -180 and 180');
    return;
  }
  
  if (isNaN(radius) || radius <= 0) {
    setError('Radius must be a positive number');
    return;
  }

  try {
    await apiClient.post('/venues', {
      name: formData.name,
      latitude: lat,
      longitude: lng,
      radius: radius
    });
    // Handle success...
  } catch (error) {
    setError(error.response?.data?.message || 'Failed to create venue');
  }
};
```

### Error Response Handling

#### Backend Error Responses
```java
@ControllerAdvice
public class GlobalExceptionHandler {
    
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
}
```

#### Frontend Error Handling
```javascript
// Group creation error handling
const handleCreateGroup = async (e) => {
  e.preventDefault();
  try {
    await apiClient.post("/groups", newGroupForm);
    setNewGroupForm({ name: '', description: '' });
    fetchGroups();
  } catch (error) {
    if (error.response?.status === 400) {
      setError('Group name already exists or invalid data provided');
    } else if (error.response?.status === 403) {
      setError('You do not have permission to create groups');
    } else {
      setError('Failed to create group. Please try again.');
    }
  }
};
```

## Performance Optimization

### Database Performance

#### Efficient Queries
```java
// Venue repository with proper indexing
public interface VenueRepository extends JpaRepository<Venue, UUID> {
    Optional<Venue> findByName(String name); // Indexed by unique constraint
    
    @Query("SELECT v FROM Venue v LEFT JOIN FETCH v.events WHERE v.id = :id")
    Optional<Venue> findByIdWithEvents(@Param("id") UUID id);
}

// Group repository with member eager loading
public interface GroupRepository extends JpaRepository<Group, UUID> {
    Optional<Group> findByName(String name);
    
    @EntityGraph(attributePaths = {"members", "members.user"})
    @Query("SELECT g FROM Group g WHERE g.id = :id")
    Optional<Group> findByIdWithMembers(@Param("id") UUID id);
}
```

#### Connection Pool Optimization
```properties
# application.properties
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=20000
spring.datasource.hikari.idle-timeout=300000
spring.datasource.hikari.max-lifetime=1200000
```

### Frontend Performance

#### Optimized State Management
```javascript
// Memoized venue calculations
const sortedVenues = useMemo(() => {
  return venues.sort((a, b) => a.name.localeCompare(b.name));
}, [venues]);

// Optimized group member filtering
const availableUsers = useMemo(() => {
  if (!allUsers.length || !groupMembers.length) return allUsers;
  
  const memberIds = new Set(groupMembers.map(member => member.id));
  return allUsers.filter(user => !memberIds.has(user.id));
}, [allUsers, groupMembers]);
```

#### Efficient API Calls
```javascript
// Debounced search for user selection
const [searchTerm, setSearchTerm] = useState('');
const [debouncedSearchTerm, setDebouncedSearchTerm] = useState('');

useEffect(() => {
  const timer = setTimeout(() => {
    setDebouncedSearchTerm(searchTerm);
  }, 300);

  return () => clearTimeout(timer);
}, [searchTerm]);

// Filter users based on debounced search
const filteredUsers = useMemo(() => {
  if (!debouncedSearchTerm) return availableUsers;
  
  return availableUsers.filter(user => 
    user.firstName.toLowerCase().includes(debouncedSearchTerm.toLowerCase()) ||
    user.lastName.toLowerCase().includes(debouncedSearchTerm.toLowerCase()) ||
    user.email.toLowerCase().includes(debouncedSearchTerm.toLowerCase())
  );
}, [availableUsers, debouncedSearchTerm]);
```

## Future Enhancements

### Advanced Venue Features
1. **Interactive Maps**: Google Maps integration for venue selection
2. **Venue Analytics**: Usage statistics and analytics
3. **Multiple Locations**: Support for venues with multiple buildings/rooms
4. **Dynamic Radius**: Time-based or event-based radius adjustments
5. **Venue Templates**: Predefined venue configurations

### Enhanced Group Management
1. **Hierarchical Groups**: Support for nested group structures
2. **Group Templates**: Reusable group configurations
3. **Bulk Operations**: Import/export group memberships
4. **Group Analytics**: Membership trends and statistics
5. **Smart Groups**: Auto-assignment based on user attributes

### Integration Improvements
1. **LDAP Integration**: Sync groups with enterprise directory services
2. **Calendar Integration**: Sync with Google Calendar, Outlook
3. **Geofencing APIs**: Integration with dedicated geofencing services
4. **IoT Integration**: Beacon-based location detection
5. **Mobile SDKs**: Enhanced mobile location services

### Administrative Features
1. **Audit Logging**: Comprehensive change tracking
2. **Backup/Restore**: Data backup and recovery mechanisms
3. **Data Export**: Export venue and group data
4. **API Rate Limiting**: Protection against API abuse
5. **Multi-Tenant Support**: Support for multiple organizations

The Group and Venue Management System provides the essential infrastructure components that enable the Digital Attendance System to organize users effectively and establish precise geographical boundaries for accurate attendance tracking. This foundation supports the complex interactions required for successful location-based attendance verification while maintaining security, performance, and ease of use.
