
### UserServiceApplication

🏷️  @SpringBootApplication @ComponentScan(basePackages={ "com.orang.userservice", "com.orang.shared.exception" })

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args |  | 

### UserStatusResponse

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | userId |  |  | 
  | private | [UserStatus](shared-library#userstatus) | status |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | from | [UserStatusResponse](#userstatusresponse)  | String userId, [UserStatus](shared-library#userstatus) status |  | 

### ContactResponse

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | id |  |  | 
  | private | UUID | requesterId |  |  | 
  | private | UUID | recipientId |  |  | 
  | private | [ContactStatus](#contactstatus) | status |  |  | 
  | private | LocalDateTime | acceptedAt |  |  | 
  | private | LocalDateTime | createdAt |  |  | 

### UserSummaryDto

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | userId |  |  | 
  | private | String | displayName |  |  | 
  | private | String | avatarUrl |  |  | 
  | private | boolean | isOnline |  |  | 

### LastSeenResponse

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | userId |  |  | 
  | private | String | lastSeenAt |  |  // ISO-8601 format: "2026-03-28T14:30:00Z" | 
  | private | boolean | isOnline |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | from | [LastSeenResponse](#lastseenresponse)  | String userId, Long lastActivityTime, boolean isOnline |  | 

### ProfileResponse

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | userId |  |  | 
  | private | String | displayName |  |  | 
  | private | String | avatarUrl |  |  | 
  | private | String | bio |  |  | 
  | private | LocalDateTime | lastSeen |  |  | 
  | private | boolean | isOnline |  |  | 

### SessionInfoResponse

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | sessionId |  |  | 
  | private | String | connectedAt |  |  // ISO-8601 format | 
  | private | String | lastActiveAt |  |  // ISO-8601 format | 
  | private | String | userAgent |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | from | [SessionInfoResponse](#sessioninforesponse)  | String sessionId, Map<Object,Object> metadata |  | 
 | [private, static] | formatTimestamp | String  | Object timestampObj |  | 

### UpdateProfileRequest

🏷️  @Data

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | displayName | @Size(min=2, max=50, message="Display name must be between 2 and 50 characters")  |  | 
  | private | String | avatarUrl | @Size(max=500, message="Avatar URL must be less than 500 characters")  |  | 
  | private | String | bio | @Size(max=500, message="Bio must be less than 500 characters")  |  | 

### BatchUserRequest

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | Set<UUID> | userIds | @NotNull(message="User IDs cannot be null") @Size(min=1, max=100, message="Must request between 1 and 100 users")  |  | 

### BatchStatusRequest

🏷️  @Data @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | List<String> | userIds | @NotEmpty(message="User IDs list cannot be empty") @Size(max=100, message="Cannot check more than 100 users at once")  |  | 


================================================================================
📦 ENTITY: com.orang.userservice.entity.Profile → profiles
🏷️  @Entity @Table(name="profiles") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder

📊 COLUMNS:
|Name | Type | Constraints| 
|------|-------|------|
  | 🔑 userId                  | UUID            | PK                             | 
  |    displayName             | String          | NOT NULL                       | 
  |    avatarUrl               | String          |                                | 
  |    bio                     | String          |                                | 
  |    lastSeen                | LocalDateTime   |                                | 
  |    createdAt               | LocalDateTime   | READONLY, GENERATED            | 
  |    updatedAt               | LocalDateTime   | READONLY, GENERATED            | 

🎨 ENUM: com.orang.userservice.entity.ContactStatus
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
PENDING
ACCEPTED
BLOCKED


================================================================================
📦 ENTITY: com.orang.userservice.entity.Contact → contacts
🏷️  @Entity @Table(name="contacts") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder

📊 COLUMNS:
|Name | Type | Constraints| 
|------|-------|------|
  | 🔑 id                      | UUID            | PK, GENERATED(UUID)            | 
  |    requester_id            | UUID            | NOT NULL                       | 
  |    recipient_id            | UUID            | NOT NULL                       | 
  |    status                  | ContactStatus   | NOT NULL                       | 
  |    acceptedAt              | LocalDateTime   |                                | 
  |    blockedBy               | UUID            |                                | 
  |    createdAt               | LocalDateTime   | READONLY, GENERATED            | 
  |    updatedAt               | LocalDateTime   | READONLY, GENERATED            | 

### UserEventListener

🏷️  @Slf4j @Component @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [ProfileService](#profileservice) | profileService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | userRegisteredEvent | void  | [UserRegisteredEvent](shared-library#userregisteredevent) event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "user.registered.queue", durable = "true"), exchange = @Exchange(value = "user.exchange", type = "topic"), key = "user.registered"))  | 

### ProfileRepository

🏷️  @Repository

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | findByDisplayNameContainingIgnoreCase | List<[Profile](#profile)>  | String displayName |  | 
 | [] | existsByUserId | boolean  | UUID userId |  | 

### JwtService

🏷️  @Service

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | SecretKey | secretKey |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | JwtService |  | @Value("${jwt.secret}") String secret |  | 
 | [public] | validateToken | Claims  | String token |  | 
 | [public] | extractUserId | UUID  | String token |  | 
 | [public] | isTokenValid | boolean  | String token |  | 

### ContactService

🏷️  @Service @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [ProfileRepository](#profilerepository) | profileRepository |  |  | 
  | private final | ContactRepository | contactRepository |  |  | 
  | private final | [PresenceService](chat-service#presenceservice) | presenceService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | sendRequest | [Contact](#contact)  | UUID requesterId, UUID recipientId | @Transactional  | 
 | [public] | acceptRequest | [Contact](#contact)  | UUID userId, UUID contactId | @Transactional  | 
 | [public] | rejectRequest | void  | UUID userId, UUID contactId | @Transactional  | 
 | [public] | cancelRequest | void  | UUID userId, UUID contactId | @Transactional  | 
 | [public] | removeContact | void  | UUID userId, UUID contactId | @Transactional  | 
 | [public] | blockUser | [Contact](#contact)  | UUID blockerId, UUID targetId | @Transactional  | 
 | [public] | unblockUser | void  | UUID unblockerId, UUID targetId | @Transactional  | 
 | [public] | getAcceptedContacts | List<[Contact](#contact)>  | UUID userId |  | 
 | [public] | getIncomingRequests | List<[Contact](#contact)>  | UUID userId |  | 
 | [public] | getOutgoingRequests | List<[Contact](#contact)>  | UUID userId |  | 
 | [public] | getBlockedUsers | List<[Contact](#contact)>  | UUID userId |  | 

### PresenceService

🏷️  @Service

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [PresenceUtils](shared-library#presenceutils) | presenceUtils |  |  | 
  | private final | RedisTemplate<String,String> | redisTemplate |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | PresenceService |  | RedisTemplate<String,String> redisTemplate |  | 
 | [public] | getUserStatus | [UserStatus](shared-library#userstatus)  | String userId |  | 
 | [public] | isUserOnline | boolean  | String userId |  | 
 | [public] | getBatchUserStatus | Map<String,[UserStatus](shared-library#userstatus)>  | List<String> userIds |  | 
 | [public] | getLastActivityTime | Long  | String userId |  | 
 | [public] | getActiveSessions | Set<String>  | String userId |  | 
 | [public] | getSessionCount | int  | String userId |  | 
 | [public] | getSessionMetadata | Map<Object,Object>  | String sessionId |  | 
 | [public] | terminateSession | boolean  | String sessionId |  | 

### ProfileService

🏷️  @Slf4j @Service @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [ProfileRepository](#profilerepository) | profileRepository |  |  | 
  | private final | [PresenceService](chat-service#presenceservice) | presenceService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | getProfileById | [ProfileResponse](#profileresponse)  | UUID userId |  | 
 | [public] | createProfile | [ProfileResponse](#profileresponse)  | UUID userId, String displayName | @Transactional  | 
 | [public] | createProfileIfNotExists | void  | UUID userId, String displayName | @Transactional  | 
 | [public] | updateProfile | [ProfileResponse](#profileresponse)  | UUID userId, [UpdateProfileRequest](#updateprofilerequest) request | @Transactional  | 
 | [public] | getBatchUserSummaries | Map<UUID,[UserSummaryDto](#usersummarydto)>  | Set<UUID> userIds |  | 
 | [public] | searchProfiles | List<[ProfileResponse](#profileresponse)>  | String query |  | 
 | [private] | toProfileResponse | [ProfileResponse](#profileresponse)  | [Profile](#profile) profile |  | 
 | [private] | toUserSummaryDto | [UserSummaryDto](#usersummarydto)  | [Profile](#profile) profile |  | 

### JwtAuthenticationFilter

🏷️  @Component @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [JwtService](chat-service#jwtservice) | jwtService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [protected] | doFilterInternal | void  | HttpServletRequest request, @NonNull HttpServletResponse response, @NonNull FilterChain filterChain | @Override  | 

### RabbitMQConfig

🏷️  @Configuration

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | jsonMessageConverter | MessageConverter  |  | @Bean  | 

### OpenApiConfig

🏷️  @Configuration

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | userServiceOpenAPI | OpenAPI  |  | @Bean  | 

### SecurityConfig

🏷️  @Configuration @EnableWebSecurity @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [JwtAuthenticationFilter](message-service#jwtauthenticationfilter) | jwtAuthenticationFilter |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | securityFilterChain | SecurityFilterChain  | HttpSecurity http | @Bean  | 

### RedisConfig

🏷️  @Configuration

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | redisTemplate | RedisTemplate<String,String>  | RedisConnectionFactory connectionFactory | @Bean  | 

### PresenceControllerTest

🏷️  @ExtendWith(MockitoExtension.class)

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | [PresenceService](chat-service#presenceservice) | presenceService | @Mock  |  | 
  | private | [PresenceController](chat-service#presencecontroller) | presenceController | @InjectMocks  |  | 
  | private static final | String | TEST_USER_ID |  |  | 
  | private static final | String | TEST_SESSION_ID |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | getUserStatus_ReturnsStatus | void  |  | @Test @DisplayName("getUserStatus returns correct status")  | 
 | [] | getLastSeen_ReturnsLastActivity | void  |  | @Test @DisplayName("getLastSeen returns last activity info")  | 
 | [] | getLastSeen_ReturnsNullWhenNeverActive | void  |  | @Test @DisplayName("getLastSeen returns null timestamp when never active")  | 
 | [] | getUserSessions_ReturnsSessions | void  |  | @Test @DisplayName("getUserSessions returns list of sessions")  | 
 | [] | getUserSessions_ReturnsEmptyList | void  |  | @Test @DisplayName("getUserSessions returns empty list when no sessions")  | 
 | [] | getBatchStatus_ReturnsMultipleStatuses | void  |  | @Test @DisplayName("getBatchStatus returns status for multiple users")  | 
 | [] | terminateSession_ValidSession_Returns204 | void  |  | @Test @DisplayName("terminateSession returns 204 when session terminated successfully")  | 
 | [] | terminateSession_NonexistentSession_Returns404 | void  |  | @Test @DisplayName("terminateSession returns 404 when session doesn't exist")  | 
 | [] | terminateSession_DifferentUser_Returns403 | void  |  | @Test @DisplayName("terminateSession returns 403 when user doesn't own the session")  | 
 | [] | terminateSession_SessionBelongsToDifferentUser_Returns403 | void  |  | @Test @DisplayName("terminateSession returns 403 when session belongs to different user")  | 

### ActiveSessionsTests

🏷️  @ExtendWith(MockitoExtension.class) @MockitoSettings(strictness=LENIENT) @Nested @DisplayName("getUserStatus()") @Nested @DisplayName("isUserOnline()") @Nested @DisplayName("getBatchUserStatus()") @Nested @DisplayName("getLastActivityTime()") @Nested @DisplayName("getSessionCount()") @Nested @DisplayName("getActiveSessions()")

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | RedisTemplate<String,String> | redisTemplate | @Mock  |  | 
  | private | SetOperations<String,String> | setOperations | @Mock  |  | 
  | private | ValueOperations<String,String> | valueOperations | @Mock  |  | 
  | private | [PresenceService](chat-service#presenceservice) | presenceService |  |  | 
  | private static final | String | TEST_USER_ID |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | setUp | void  |  | @BeforeEach  | 
 | [] | returnsOfflineWhenNoSessions | void  |  | @Test @DisplayName("returns OFFLINE when no sessions exist")  | 
 | [] | returnsOfflineWhenSessionsKeyNull | void  |  | @Test @DisplayName("returns OFFLINE when sessions key is null")  | 
 | [] | returnsOnlineWhenActiveRecently | void  |  | @Test @DisplayName("returns ONLINE when session exists and activity is recent")  | 
 | [] | returnsAwayWhenIdleShortTime | void  |  | @Test @DisplayName("returns AWAY when session exists but idle 2-10 minutes")  | 
 | [] | returnsOfflineWhenIdleTooLong | void  |  | @Test @DisplayName("returns OFFLINE when session exists but idle over 10 minutes")  | 
 | [] | returnsOfflineWhenNoActivityRecord | void  |  | @Test @DisplayName("returns OFFLINE when session exists but no activity record")  | 
 | [] | returnsTrueWhenOnline | void  |  | @Test @DisplayName("returns true when user is ONLINE")  | 
 | [] | returnsTrueWhenAway | void  |  | @Test @DisplayName("returns true when user is AWAY")  | 
 | [] | returnsFalseWhenOffline | void  |  | @Test @DisplayName("returns false when user is OFFLINE")  | 
 | [] | returnsStatusForMultipleUsers | void  |  | @Test @DisplayName("returns status for multiple users")  | 
 | [] | returnsTimestampWhenExists | void  |  | @Test @DisplayName("returns timestamp when activity exists")  | 
 | [] | returnsNullWhenNoActivity | void  |  | @Test @DisplayName("returns null when no activity record")  | 
 | [] | returnsCorrectCount | void  |  | @Test @DisplayName("returns correct session count")  | 
 | [] | returnsZeroWhenNoSessions | void  |  | @Test @DisplayName("returns zero when no sessions")  | 
 | [] | returnsSessionIds | void  |  | @Test @DisplayName("returns set of session IDs")  | 
 | [] | returnsEmptySetWhenNoSessions | void  |  | @Test @DisplayName("returns empty set when no sessions")  | 

### UserServiceApplicationTests

🏷️  @SpringBootTest

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | contextLoads | void  |  | @Test  | 
