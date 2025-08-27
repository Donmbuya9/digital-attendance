# Authentication System Documentation

## Overview

The Authentication System provides secure access control for both administrators and attendees in the Digital Attendance System. It implements JWT-based stateless authentication with role-based authorization, ensuring secure and scalable user management across the entire application.

## Architecture Components

### Backend Authentication Architecture

#### JWT Service (`JwtService.java`)
**Core Responsibilities:**
- Token generation and validation
- User claim extraction
- Token expiration management
- Secret key management

```java
@Service
public class JwtService {
    private static final String SECRET_KEY = "your-secret-key";
    private static final long JWT_EXPIRATION = 86400000; // 24 hours

    public String generateToken(UserDetails userDetails) {
        return createToken(new HashMap<>(), userDetails);
    }

    public Boolean isTokenValid(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        return (username.equals(userDetails.getUsername()) && !isTokenExpired(token));
    }
}
```

#### Authentication Filter (`JwtAuthenticationFilter.java`)
**Request Processing Pipeline:**
```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                  HttpServletResponse response, 
                                  FilterChain filterChain) throws ServletException, IOException {
        
        final String authHeader = request.getHeader("Authorization");
        final String jwt;
        final String userEmail;

        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        jwt = authHeader.substring(7);
        userEmail = jwtService.extractUsername(jwt);

        if (userEmail != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = this.userDetailsService.loadUserByUsername(userEmail);
            if (jwtService.isTokenValid(jwt, userDetails)) {
                UsernamePasswordAuthenticationToken authToken = new UsernamePasswordAuthenticationToken(
                        userDetails,
                        null,
                        userDetails.getAuthorities()
                );
                authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }
        filterChain.doFilter(request, response);
    }
}
```

#### Security Configuration (`SecurityConfig.java`)
**Security Chain Setup:**
```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/api/v1/auth/**").permitAll()
                .anyRequest().authenticated()
            )
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )
            .authenticationProvider(authenticationProvider)
            .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
        
        return http.build();
    }
}
```

#### Application Configuration (`ApplicationConfig.java`)
**Bean Configuration:**
```java
@Configuration
@RequiredArgsConstructor
public class ApplicationConfig {
    
    @Bean
    public UserDetailsService userDetailsService() {
        return username -> userRepository.findByEmail(username)
                .orElseThrow(() -> new UsernameNotFoundException("User not found: " + username));
    }

    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider authProvider = new DaoAuthenticationProvider();
        authProvider.setUserDetailsService(userDetailsService());
        authProvider.setPasswordEncoder(passwordEncoder());
        return authProvider;
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

### Frontend Authentication Architecture

#### API Client Configuration (`apiClient.js`)
**Axios Configuration with Interceptors:**
```javascript
const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_BASE_URL || 'http://localhost:8080/api/v1',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor - automatically attach JWT token
apiClient.interceptors.request.use(
  (config) => {
    if (typeof window !== 'undefined') {
      const token = localStorage.getItem('authToken');
      if (token) {
        config.headers.Authorization = `Bearer ${token}`;
      }
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Response interceptor - handle auth errors
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      if (typeof window !== 'undefined') {
        localStorage.removeItem('authToken');
      }
      console.warn('Unauthorized access. Token may be expired.');
    }
    return Promise.reject(error);
  }
);
```

#### Authentication Context (`AuthContext.js`)
**Global State Management:**
```javascript
const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const router = useRouter();

  // Initialize authentication state
  useEffect(() => {
    const token = localStorage.getItem('authToken');
    if (token) {
      apiClient.get('/auth/me')
        .then(response => {
          setUser(response.data);
        })
        .catch(() => {
          localStorage.removeItem('authToken');
          setUser(null);
        })
        .finally(() => {
          setLoading(false);
        });
    } else {
      setLoading(false);
    }
  }, []);

  const login = async (email, password) => {
    const response = await apiClient.post('/auth/login', { email, password });
    const { token, user: userData } = response.data;

    localStorage.setItem('authToken', token);
    setUser(userData);

    // Role-based redirection
    if (userData.role === 'ADMINISTRATOR') {
      router.push('/admin-dashboard');
    } else {
      router.push('/my-events');
    }
  };

  const logout = () => {
    localStorage.removeItem('authToken');
    setUser(null);
    router.push('/login');
  };

  return (
    <AuthContext.Provider value={{ user, loading, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
};
```

## Authentication Flows

### Administrator Authentication Flow

#### 1. Login Process
**Frontend Login Component (`app/login/page.jsx`):**
```javascript
function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);
  const { login } = useAuth();

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);
    setError('');

    try {
      await login(email, password);
      // Redirection handled by AuthContext
    } catch (err) {
      setError(err.response?.data?.message || 'Login failed');
    } finally {
      setLoading(false);
    }
  };
}
```

**Backend Login Endpoint (`AuthController.java`):**
```java
@PostMapping("/login")
public ResponseEntity<AuthResponse> login(@RequestBody LoginRequest request) {
    return ResponseEntity.ok(authService.login(request));
}
```

**Login Service Logic (`AuthService.java`):**
```java
public AuthResponse login(LoginRequest request) {
    try {
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        request.getEmail(),
                        request.getPassword()
                )
        );
    } catch (Exception e) {
        throw new BadCredentialsException("Invalid email or password.");
    }

    User user = userRepository.findByEmail(request.getEmail())
            .orElseThrow(() -> new IllegalStateException("User not found"));

    String jwtToken = jwtService.generateToken(user);

    return AuthResponse.builder()
            .token(jwtToken)
            .user(mapToUserProfileDto(user))
            .build();
}
```

#### 2. Administrator Dashboard Access
**Admin Layout Protection (`app/(admin)/layout.jsx`):**
```javascript
function AdminLayoutContent({ children }) {
  const { user, logout } = useAuth();
  const pathname = usePathname();

  // Role-based access control
  if (user && user.role !== "ADMINISTRATOR") {
    return (
      <div className="flex items-center justify-center min-h-screen bg-gray-100">
        <div className="bg-white p-8 rounded-lg shadow-md max-w-md w-full text-center">
          <h1 className="text-2xl font-bold text-red-600 mb-4">Access Denied</h1>
          <p className="text-gray-600 mb-6">
            You need administrator privileges to access this area.
          </p>
          <Link href="/dashboard">
            <Button>Go to Dashboard</Button>
          </Link>
        </div>
      </div>
    );
  }

  return (
    <SidebarProvider>
      <AdminSidebar />
      <SidebarInset>
        <AdminHeader />
        <main className="flex-1">
          {children}
        </main>
      </SidebarInset>
    </SidebarProvider>
  );
}
```

#### 3. Admin API Access Control
**Backend Admin Endpoints:**
```java
@RestController
@RequestMapping("/api/v1/venues")
@PreAuthorize("hasRole('ADMINISTRATOR')")
public class VenueController {
    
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
}
```

### Attendee Authentication Flow

#### 1. Attendee Login Process
**Same login mechanism but different redirection:**
```javascript
// In AuthContext.js login function
if (userData.role === 'ADMINISTRATOR') {
  router.push('/admin-dashboard');
} else {
  router.push('/my-events'); // Attendee redirection
}
```

#### 2. Attendee Dashboard Access
**Attendee Layout (`app/(attendee)/layout.jsx`):**
```javascript
export default function AttendeeLayout({ children }) {
  const { user, loading, logout } = useAuth();
  const router = useRouter();

  useEffect(() => {
    // Redirect admins to admin dashboard
    if (!loading && user && user.role === 'ADMINISTRATOR') {
      router.push('/admin-dashboard');
    }
  }, [user, loading, router]);

  return (
    <ProtectedRoute>
      <div className="flex flex-col min-h-screen">
        <header className="flex h-16 items-center justify-between border-b px-6 bg-white">
          <Link className="flex items-center gap-2 font-semibold" href="/my-events">
            <Calendar className="h-6 w-6" />
            <span>Attendance Portal</span>
          </Link>
          <Button onClick={logout} variant="outline">Logout</Button>
        </header>
        <main className="flex-1 p-6 bg-gray-50">
          {children}
        </main>
      </div>
    </ProtectedRoute>
  );
}
```

#### 3. Attendee API Access Control
**Backend Attendee Endpoints:**
```java
@GetMapping("/attendee/events")
@PreAuthorize("hasRole('ATTENDEE')")
public ResponseEntity<List<EventResponseDto>> getMyEvents(Principal principal) {
    return ResponseEntity.ok(eventService.getEventsForUser(principal));
}

@PostMapping("/events/{eventId}/attendance/mark")
@PreAuthorize("hasRole('ATTENDEE')")
public ResponseEntity<Void> markAttendance(
        @PathVariable UUID eventId,
        @RequestBody MarkAttendanceRequest request,
        Principal principal) {
    eventService.markAttendance(eventId, request, principal);
    return ResponseEntity.ok().build();
}
```

## Role-Based Authorization System

### Backend Authorization Implementation

#### User Role Definition
```java
public enum UserRole {
    ATTENDEE,      // Can view events and mark attendance
    ADMINISTRATOR  // Full system management capabilities
}
```

#### Authority Mapping
```java
// In User.java (UserDetails implementation)
@Override
public Collection<? extends GrantedAuthority> getAuthorities() {
    return List.of(new SimpleGrantedAuthority("ROLE_" + role.name()));
}
```

#### Method-Level Security
```java
// Class-level authorization
@PreAuthorize("hasRole('ADMINISTRATOR')")
@RestController
@RequestMapping("/api/v1/groups")
public class GroupController {
    // All methods require ADMINISTRATOR role
}

// Method-level authorization
@PostMapping("/events/{eventId}/attendance/start")
@PreAuthorize("hasRole('ADMINISTRATOR')")
public ResponseEntity<StartAttendanceResponse> startAttendance(@PathVariable UUID eventId) {
    return ResponseEntity.ok(eventService.startAttendance(eventId));
}
```

### Frontend Authorization Implementation

#### Route Protection
```javascript
const ProtectedRoute = ({ children }) => {
  const { user, loading } = useAuth();
  const router = useRouter();

  useEffect(() => {
    if (!loading && !user) {
      router.push('/login');
    }
  }, [user, loading, router]);

  if (loading || !user) {
    return (
      <div className="flex items-center justify-center min-h-screen">
        <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-gray-900"></div>
      </div>
    );
  }

  return children;
};
```

#### Conditional Feature Access
```javascript
// Navigation menu based on role
const navigation = [
  { name: "Admin Dashboard", href: "/admin-dashboard", icon: Home },
  { name: "Users", href: "/users", icon: Users },
  { name: "Venues", href: "/venues", icon: MapPin },
  { name: "Groups", href: "/groups", icon: UserCheck },
  { name: "Events", href: "/events", icon: Calendar },
  { name: "Live Attendance", href: "/live-attendance", icon: Activity },
];

// Only shown in admin layout
{user?.role === 'ADMINISTRATOR' && (
  <SidebarMenu>
    {navigation.map((item) => (
      <SidebarMenuItem key={item.name}>
        <SidebarMenuButton asChild>
          <Link href={item.href}>
            <item.icon className="size-4" />
            <span>{item.name}</span>
          </Link>
        </SidebarMenuButton>
      </SidebarMenuItem>
    ))}
  </SidebarMenu>
)}
```

## Security Features

### Token Security

#### JWT Token Structure
**Claims Included:**
- User ID (UUID)
- Email address
- Role information
- Issued at timestamp
- Expiration timestamp

#### Token Validation Process
```java
public Boolean isTokenValid(String token, UserDetails userDetails) {
    final String username = extractUsername(token);
    return (username.equals(userDetails.getUsername()) && !isTokenExpired(token));
}

private Boolean isTokenExpired(String token) {
    return extractExpiration(token).before(new Date());
}
```

### Password Security

#### BCrypt Implementation
```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}

// In AuthService.java
public AuthResponse register(RegisterRequest request) {
    var user = User.builder()
            .firstName(request.getFirstName())
            .lastName(request.getLastName())
            .email(request.getEmail())
            .password(passwordEncoder.encode(request.getPassword())) // BCrypt hashing
            .role(request.getRole())
            .build();
    
    userRepository.save(user);
    var jwtToken = jwtService.generateToken(user);
    
    return AuthResponse.builder()
            .token(jwtToken)
            .user(mapToUserProfileDto(user))
            .build();
}
```

### Session Management

#### Stateless Design
- No server-side session storage
- JWT tokens contain all necessary user information
- Token validation on every request
- Automatic cleanup of expired tokens

#### Frontend Token Management
```javascript
// Automatic token cleanup on logout
const logout = () => {
  localStorage.removeItem('authToken');
  setUser(null);
  router.push('/login');
};

// Automatic token cleanup on 401 responses
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('authToken');
      // Optional: trigger logout flow
    }
    return Promise.reject(error);
  }
);
```

## Error Handling

### Authentication Errors

#### Backend Error Responses
```java
@ControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(BadCredentialsException.class)
    public ResponseEntity<ErrorResponse> handleBadCredentials(BadCredentialsException ex) {
        ErrorResponse error = ErrorResponse.builder()
                .timestamp(Instant.now())
                .status(401)
                .error("Unauthorized")
                .message("Invalid email or password")
                .build();
        return ResponseEntity.status(401).body(error);
    }

    @ExceptionHandler(UsernameNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleUserNotFound(UsernameNotFoundException ex) {
        ErrorResponse error = ErrorResponse.builder()
                .timestamp(Instant.now())
                .status(404)
                .error("Not Found")
                .message("User not found")
                .build();
        return ResponseEntity.status(404).body(error);
    }
}
```

#### Frontend Error Handling
```javascript
// Login error handling
const handleSubmit = async (e) => {
  e.preventDefault();
  setLoading(true);
  setError('');

  try {
    await login(email, password);
  } catch (err) {
    if (err.response?.status === 401) {
      setError('Invalid email or password');
    } else if (err.response?.status === 403) {
      setError('Account access denied');
    } else {
      setError('Login failed. Please try again.');
    }
  } finally {
    setLoading(false);
  }
};
```

### Authorization Errors

#### Access Denied Handling
```javascript
// Admin layout access denial
if (user && user.role !== "ADMINISTRATOR") {
  return (
    <div className="flex items-center justify-center min-h-screen bg-gray-100">
      <div className="bg-white p-8 rounded-lg shadow-md max-w-md w-full text-center">
        <h1 className="text-2xl font-bold text-red-600 mb-4">Access Denied</h1>
        <p className="text-gray-600 mb-6">
          You need administrator privileges to access this area.
        </p>
        <Link href="/dashboard">
          <Button>Go to Dashboard</Button>
        </Link>
      </div>
    </div>
  );
}
```

## Performance Considerations

### Token Optimization
- **Minimal Claims**: Only essential user information in JWT
- **Appropriate Expiry**: 24-hour token lifetime balances security and usability
- **Client-Side Caching**: User profile cached in context to reduce API calls

### Database Optimization
- **Email Indexing**: Fast user lookup by email
- **Connection Pooling**: Efficient database connection management
- **Lazy Loading**: User relationships loaded only when needed

### Frontend Optimization
- **Context Optimization**: Minimal re-renders with proper dependency management
- **Route Guards**: Efficient redirection without API calls
- **Token Validation**: Client-side token expiry checks before API calls

## Integration with Other Systems

### Event Management Integration
```java
@PostMapping("/events/{eventId}/attendance/mark")
@PreAuthorize("hasRole('ATTENDEE')")
public ResponseEntity<Void> markAttendance(
        @PathVariable UUID eventId,
        @RequestBody MarkAttendanceRequest request,
        Principal principal) {
    eventService.markAttendance(eventId, request, principal);
    return ResponseEntity.ok().build();
}
```

### Group Management Integration
```java
@PostMapping("/{groupId}/members")
@PreAuthorize("hasRole('ADMINISTRATOR')")
public ResponseEntity<Void> addMember(@PathVariable UUID groupId, @RequestBody AddMemberRequest request) {
    groupService.addMemberToGroup(groupId, request.getUserId());
    return ResponseEntity.ok().build();
}
```

## Future Enhancements

### Security Improvements
1. **Multi-Factor Authentication (MFA)**
2. **Refresh Token Implementation**
3. **Rate Limiting for Authentication Endpoints**
4. **Account Lockout Policies**
5. **Password Complexity Requirements**

### User Experience Improvements
1. **Remember Me Functionality**
2. **Single Sign-On (SSO) Integration**
3. **Social Login Options**
4. **Password Reset via Email**
5. **Profile Management Interface**

### Administrative Features
1. **User Activity Logging**
2. **Session Management Dashboard**
3. **Bulk User Operations**
4. **Advanced Role Management**
5. **API Key Management for System Integration**

The Authentication System provides a robust, secure foundation for the Digital Attendance System, ensuring proper access control while maintaining excellent user experience for both administrators and attendees.
