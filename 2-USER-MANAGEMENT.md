# User Management System Documentation

## Overview

The User Management System is the foundational component of the Digital Attendance System, handling user authentication, authorization, and profile management. It supports two distinct user roles with different capabilities and provides secure access control throughout the application.

## System Architecture

### Backend Components

#### User Entity (`User.java`)
```java
@Entity
@Table(name = "users")
public class User implements UserDetails {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;
    
    @Column(nullable = false, length = 50)
    private String firstName;
    
    @Column(nullable = false, length = 50)
    private String lastName;
    
    @Column(nullable = false, unique = true)
    private String email;
    
    @Column(nullable = false)
    private String password; // BCrypt hashed
    
    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private UserRole role; // ADMINISTRATOR or ATTENDEE
}
```

**Key Features:**
- **UUID Primary Keys**: Ensures global uniqueness and security
- **Spring Security Integration**: Implements UserDetails interface
- **Email Uniqueness**: Enforced at database level
- **Password Security**: BCrypt hashing with salt
- **Role-Based Design**: Single role per user for simplicity

#### User Roles (`UserRole.java`)
```java
public enum UserRole {
    ATTENDEE,      // Can view events and mark attendance
    ADMINISTRATOR  // Full system management capabilities
}
```

#### Authentication Service (`AuthService.java`)
**Core Methods:**
- `register(RegisterRequest)`: Creates new user accounts with role assignment
- `login(LoginRequest)`: Authenticates users and generates JWT tokens
- `getMyProfile(Principal)`: Retrieves current user profile information

**Security Implementation:**
```java
@Override
public Collection<? extends GrantedAuthority> getAuthorities() {
    return List.of(new SimpleGrantedAuthority("ROLE_" + role.name()));
}
```

#### User Repository (`UserRepository.java`)
```java
public interface UserRepository extends JpaRepository<User, UUID> {
    Optional<User> findByEmail(String email);
}
```

### Frontend Components

#### Authentication Context (`AuthContext.js`)
**State Management:**
```javascript
const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  // Auto-login on app start
  useEffect(() => {
    const token = localStorage.getItem('authToken');
    if (token) {
      apiClient.get('/auth/me')
        .then(response => setUser(response.data))
        .catch(() => localStorage.removeItem('authToken'))
        .finally(() => setLoading(false));
    } else {
      setLoading(false);
    }
  }, []);
```

**Core Functions:**
- **Auto-Authentication**: Validates stored tokens on app startup
- **Role-Based Routing**: Redirects users based on their roles
- **Token Management**: Handles token storage and cleanup

#### Protected Route Component (`ProtectedRoute.jsx`)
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
    return <LoadingSpinner />;
  }

  return children;
};
```

#### User Layouts
**Admin Layout (`app/(admin)/layout.jsx`)**:
- Sidebar navigation with role-specific menu items
- Access control for administrator-only features
- Integrated logout functionality

**Attendee Layout (`app/(attendee)/layout.jsx`)**:
- Simplified navigation for attendee features
- Automatic redirection for non-attendee users
- Event-focused interface design

## User Flow Documentation

### Registration Flow

#### Backend Process:
1. **Input Validation**:
   ```java
   // Email uniqueness check
   if (userRepository.findByEmail(request.getEmail()).isPresent()) {
       throw new IllegalStateException("User already exists");
   }
   ```

2. **Password Security**:
   ```java
   // BCrypt password hashing
   .password(passwordEncoder.encode(request.getPassword()))
   ```

3. **User Creation**:
   ```java
   User user = User.builder()
       .firstName(request.getFirstName())
       .lastName(request.getLastName())
       .email(request.getEmail())
       .password(passwordEncoder.encode(request.getPassword()))
       .role(request.getRole())
       .build();
   ```

4. **JWT Generation**:
   ```java
   String jwtToken = jwtService.generateToken(user);
   return AuthResponse.builder()
       .token(jwtToken)
       .user(mapToUserProfileDto(user))
       .build();
   ```

#### Frontend Process:
1. **Form Submission**:
   ```javascript
   const handleSubmit = async (e) => {
     e.preventDefault();
     try {
       const response = await authService.register(formData);
       // Automatic login and redirection
     } catch (error) {
       setError(error.response?.data?.message);
     }
   };
   ```

2. **Automatic Authentication**: New users are immediately logged in
3. **Role-Based Redirection**: Users redirected to appropriate dashboard

### Login Flow

#### Backend Authentication:
1. **Credential Validation**:
   ```java
   authenticationManager.authenticate(
       new UsernamePasswordAuthenticationToken(
           request.getEmail(),
           request.getPassword()
       )
   );
   ```

2. **User Retrieval**:
   ```java
   User user = userRepository.findByEmail(request.getEmail())
       .orElseThrow(() -> new IllegalStateException("User not found"));
   ```

3. **Token Generation**: JWT with 24-hour expiry
4. **Response Formatting**: User profile + JWT token

#### Frontend Authentication:
1. **Credential Submission**:
   ```javascript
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
   ```

2. **Token Storage**: Secure localStorage storage
3. **State Management**: Global user state update
4. **Navigation**: Automatic redirection to appropriate interface

### Profile Management Flow

#### Profile Retrieval:
```java
@GetMapping("/me")
public ResponseEntity<UserProfileDto> getMyProfile(Principal principal) {
    return ResponseEntity.ok(authService.getMyProfile(principal));
}
```

#### Frontend Profile Access:
```javascript
const getCurrentUser = async () => {
  const response = await apiClient.get('/auth/me');
  return response.data;
};
```

## Integration Patterns

### JWT Token Management

#### Token Structure:
- **Header**: Algorithm and token type
- **Payload**: User ID, email, role, expiration
- **Signature**: HMAC-SHA256 signed secret

#### Token Validation:
```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                  HttpServletResponse response, 
                                  FilterChain filterChain) {
        String jwt = extractTokenFromRequest(request);
        if (jwt != null && jwtService.isTokenValid(jwt)) {
            UserDetails userDetails = userDetailsService.loadUserByUsername(
                jwtService.extractUsername(jwt)
            );
            // Set authentication context
        }
    }
}
```

#### Frontend Token Handling:
```javascript
// Automatic token attachment
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('authToken');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Automatic token cleanup on 401
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('authToken');
      // Redirect to login
    }
    return Promise.reject(error);
  }
);
```

### Role-Based Access Control

#### Backend Security:
```java
// Controller-level security
@PreAuthorize("hasRole('ADMINISTRATOR')")
@RestController
@RequestMapping("/api/v1/admin")
public class AdminController {
    // Admin-only endpoints
}

// Method-level security
@PostMapping("/events")
@PreAuthorize("hasRole('ADMINISTRATOR')")
public ResponseEntity<EventResponseDto> createEvent(@RequestBody EventRequestDto requestDto) {
    return ResponseEntity.ok(eventService.createEvent(requestDto));
}
```

#### Frontend Access Control:
```javascript
// Route protection
export default function AdminLayout({ children }) {
  const { user } = useAuth();
  
  if (user && user.role !== "ADMINISTRATOR") {
    return <AccessDenied />;
  }
  
  return <AdminLayoutContent>{children}</AdminLayoutContent>;
}

// Conditional rendering
{user?.role === 'ADMINISTRATOR' && (
  <AdminFeatures />
)}
```

## Security Considerations

### Password Security
- **BCrypt Hashing**: Industry-standard password hashing
- **Salt Generation**: Automatic salt generation per password
- **Minimum Requirements**: 8-character minimum length
- **No Plain Text**: Passwords never stored in plain text

### Session Management
- **Stateless Design**: No server-side session storage
- **JWT Expiry**: 24-hour token lifetime
- **Automatic Cleanup**: Invalid tokens automatically removed
- **Secure Storage**: Tokens stored in localStorage with automatic cleanup

### Access Control
- **Principle of Least Privilege**: Users have minimum required permissions
- **Role Validation**: Server-side role validation on every request
- **Route Protection**: Frontend route guards prevent unauthorized access
- **API Security**: All sensitive endpoints require authentication

## Error Handling

### Backend Error Responses:
```java
@ControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(IllegalStateException.class)
    public ResponseEntity<ErrorResponse> handleIllegalState(IllegalStateException ex) {
        return ResponseEntity.badRequest()
            .body(new ErrorResponse(ex.getMessage()));
    }
}
```

### Frontend Error Handling:
```javascript
// Login error handling
try {
  await login(email, password);
} catch (error) {
  if (error.response?.status === 401) {
    setError('Invalid email or password');
  } else {
    setError('Login failed. Please try again.');
  }
}
```

## Performance Optimization

### Database Optimization:
- **UUID Indexing**: Efficient primary key lookups
- **Email Indexing**: Fast email-based user queries
- **Connection Pooling**: Efficient database connection management

### Frontend Optimization:
- **Context Optimization**: Minimal re-renders with proper dependency arrays
- **Token Validation**: Cached user state to avoid repeated API calls
- **Lazy Loading**: Route-based code splitting for faster initial loads

## Future Enhancements

### Recommended Improvements:
1. **Multi-Factor Authentication**: SMS/Email verification
2. **Password Reset**: Secure password recovery system
3. **Account Locking**: Failed login attempt protection
4. **Session Management**: Advanced session tracking and management
5. **Audit Logging**: User activity tracking and logging
6. **Profile Pictures**: User avatar upload and management
7. **Bulk User Import**: CSV/Excel import for mass user creation
8. **Advanced Permissions**: Granular permission system beyond roles

### Integration Opportunities:
1. **LDAP/Active Directory**: Enterprise authentication integration
2. **OAuth2/OpenID**: Social login integration
3. **SAML**: Single sign-on for enterprise environments
4. **API Rate Limiting**: Protection against abuse
5. **User Analytics**: Usage patterns and insights

The User Management System provides a robust foundation for the Digital Attendance System, ensuring secure authentication, proper authorization, and seamless user experience across both administrator and attendee workflows.
