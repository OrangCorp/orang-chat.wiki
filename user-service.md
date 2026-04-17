
### UserServiceApplication

Annotations :🏷️  @SpringBootApplication @ComponentScan(basePackages={ "com.orang.userservice", "com.orang.shared.exception" })


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args | null | 

### UserStatusResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | userId |  |  | 
  | private | [UserStatus](shared-library#userstatus) | status |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | from | [UserStatusResponse](#userstatusresponse)  | String userId, [UserStatus](shared-library#userstatus) status | null | 

### ContactResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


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

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | userId |  |  | 
  | private | String | displayName |  |  | 
  | private | String | avatarUrl |  |  | 
  | private | boolean | isOnline |  |  | 

### LastSeenResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | userId |  |  | 
  | private | String | lastSeenAt |  |  // ISO-8601 format: "2026-03-28T14:30:00Z" | 
  | private | boolean | isOnline |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | from | [LastSeenResponse](#lastseenresponse)  | String userId, Long lastActivityTime, boolean isOnline | null | 

### ProfileResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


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

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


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
 | [public, static] | from | [SessionInfoResponse](#sessioninforesponse)  | String sessionId, Map<Object,Object> metadata | null | 
 | [private, static] | formatTimestamp | String  | Object timestampObj | null | 

### UpdateProfileRequest

Annotations :🏷️  @Data


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | displayName | @Size(min=2, max=50, message="Display name must be between 2 and 50 characters")  |  | 
  | private | String | avatarUrl | @Size(max=500, message="Avatar URL must be less than 500 characters")  |  | 
  | private | String | bio | @Size(max=500, message="Bio must be less than 500 characters")  |  | 

### BatchUserRequest

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | Set<UUID> | userIds | @NotNull(message="User IDs cannot be null") @Size(min=1, max=100, message="Must request between 1 and 100 users")  |  | 

### BatchStatusRequest

Annotations :🏷️  @Data @NoArgsConstructor @AllArgsConstructor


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

Annotations :🏷️  @Slf4j @Component @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [ProfileService](#profileservice) | profileService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | userRegisteredEvent | void  | [UserRegisteredEvent](shared-library#userregisteredevent) event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "user.registered.queue", durable = "true"), exchange = @Exchange(value = "user.exchange", type = "topic"), key = "user.registered")) null | 

### ProfileRepository

Annotations :🏷️  @Repository


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | findByDisplayNameContainingIgnoreCase | List<[Profile](#profile)>  | String displayName | null | 
 | [] | existsByUserId | boolean  | UUID userId | null | 

### JwtService

Annotations :🏷️  @Service


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | SecretKey | secretKey |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | JwtService |  | @Value("${jwt.secret}") String secret | null | 
 | [public] | validateToken | Claims  | String token | null | 
 | [public] | extractUserId | UUID  | String token | null | 
 | [public] | isTokenValid | boolean  | String token | null | 

### ContactService

Annotations :🏷️  @Service @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [ProfileRepository](#profilerepository) | profileRepository |  |  | 
  | private final | ContactRepository | contactRepository |  |  | 
  | private final | [PresenceService](chat-service#presenceservice) | presenceService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | sendRequest | [Contact](#contact)  | UUID requesterId, UUID recipientId | @Transactional null | 
 | [public] | acceptRequest | [Contact](#contact)  | UUID userId, UUID contactId | @Transactional null | 
 | [public] | rejectRequest | void  | UUID userId, UUID contactId | @Transactional null | 
 | [public] | cancelRequest | void  | UUID userId, UUID contactId | @Transactional null | 
 | [public] | removeContact | void  | UUID userId, UUID contactId | @Transactional null | 
 | [public] | blockUser | [Contact](#contact)  | UUID blockerId, UUID targetId | @Transactional null | 
 | [public] | unblockUser | void  | UUID unblockerId, UUID targetId | @Transactional null | 
 | [public] | getAcceptedContacts | List<[Contact](#contact)>  | UUID userId | null | 
 | [public] | getIncomingRequests | List<[Contact](#contact)>  | UUID userId | null | 
 | [public] | getOutgoingRequests | List<[Contact](#contact)>  | UUID userId | null | 
 | [public] | getBlockedUsers | List<[Contact](#contact)>  | UUID userId | null | 

### PresenceService

Annotations :🏷️  @Service

Comment:
 * Service for querying user presence/online status.
 *
 * This is a READ-ONLY service. Session management (add/remove)
 * happens in Chat Service.
 

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [PresenceUtils](shared-library#presenceutils) | presenceUtils |  |  | 
  | private final | RedisTemplate<String,String> | redisTemplate |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | PresenceService |  | RedisTemplate<String,String> redisTemplate | null | 
 | [public] | getUserStatus | [UserStatus](shared-library#userstatus)  | String userId | Gets a user's current status. * * @param userId the user ID * @return ONLINE, AWAY, or OFFLINE | 
 | [public] | isUserOnline | boolean  | String userId | Checks if user is online (ONLINE or AWAY). * * @param userId the user ID * @return true if user has active sessions | 
 | [public] | getBatchUserStatus | Map<String,[UserStatus](shared-library#userstatus)>  | List<String> userIds | Gets status for multiple users at once. * * @param userIds list of user IDs * @return map of userId -> status | 
 | [public] | getLastActivityTime | Long  | String userId | Gets last activity timestamp for "Last seen X ago" feature. * * @param userId the user ID * @return epoch seconds, or null if unknown | 
 | [public] | getActiveSessions | Set<String>  | String userId | Gets all active session IDs for a user. * * @param userId the user ID * @return set of session IDs | 
 | [public] | getSessionCount | int  | String userId | Gets the number of active sessions. * * @param userId the user ID * @return session count | 
 | [public] | getSessionMetadata | Map<Object,Object>  | String sessionId | Gets metadata for a specific session. * * @param sessionId the session ID * @return metadata map (userId, connectedAt, userAgent, etc.) | 
 | [public] | terminateSession | boolean  | String sessionId | null | 

### ProfileService

Annotations :🏷️  @Slf4j @Service @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [ProfileRepository](#profilerepository) | profileRepository |  |  | 
  | private final | [PresenceService](chat-service#presenceservice) | presenceService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | getProfileById | [ProfileResponse](#profileresponse)  | UUID userId | null | 
 | [public] | createProfile | [ProfileResponse](#profileresponse)  | UUID userId, String displayName | @Transactional For Rest API | 
 | [public] | createProfileIfNotExists | void  | UUID userId, String displayName | @Transactional For event listeners - idempotent | 
 | [public] | updateProfile | [ProfileResponse](#profileresponse)  | UUID userId, [UpdateProfileRequest](#updateprofilerequest) request | @Transactional null | 
 | [public] | getBatchUserSummaries | Map<UUID,[UserSummaryDto](#usersummarydto)>  | Set<UUID> userIds | null | 
 | [public] | searchProfiles | List<[ProfileResponse](#profileresponse)>  | String query | null | 
 | [private] | toProfileResponse | [ProfileResponse](#profileresponse)  | [Profile](#profile) profile | null | 
 | [private] | toUserSummaryDto | [UserSummaryDto](#usersummarydto)  | [Profile](#profile) profile | null | 

### JwtAuthenticationFilter

Annotations :🏷️  @Component @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [JwtService](chat-service#jwtservice) | jwtService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [protected] | doFilterInternal | void  | HttpServletRequest request, @NonNull HttpServletResponse response, @NonNull FilterChain filterChain | @Override null | 

### RabbitMQConfig

Annotations :🏷️  @Configuration


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | jsonMessageConverter | MessageConverter  |  | @Bean null | 

### OpenApiConfig

Annotations :🏷️  @Configuration


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | userServiceOpenAPI | OpenAPI  |  | @Bean null | 

### SecurityConfig

Annotations :🏷️  @Configuration @EnableWebSecurity @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [JwtAuthenticationFilter](notification-service#jwtauthenticationfilter) | jwtAuthenticationFilter |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | securityFilterChain | SecurityFilterChain  | HttpSecurity http | @Bean null | 

### RedisConfig

Annotations :🏷️  @Configuration


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | redisTemplate | RedisTemplate<String,String>  | RedisConnectionFactory connectionFactory | @Bean null | 

### PresenceControllerTest

Annotations :🏷️  @ExtendWith(MockitoExtension.class)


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
 | [] | getUserStatus_ReturnsStatus | void  |  | @Test @DisplayName("getUserStatus returns correct status") null | 
 | [] | getLastSeen_ReturnsLastActivity | void  |  | @Test @DisplayName("getLastSeen returns last activity info") null | 
 | [] | getLastSeen_ReturnsNullWhenNeverActive | void  |  | @Test @DisplayName("getLastSeen returns null timestamp when never active") null | 
 | [] | getUserSessions_ReturnsSessions | void  |  | @Test @DisplayName("getUserSessions returns list of sessions") null | 
 | [] | getUserSessions_ReturnsEmptyList | void  |  | @Test @DisplayName("getUserSessions returns empty list when no sessions") null | 
 | [] | getBatchStatus_ReturnsMultipleStatuses | void  |  | @Test @DisplayName("getBatchStatus returns status for multiple users") null | 
 | [] | terminateSession_ValidSession_Returns204 | void  |  | @Test @DisplayName("terminateSession returns 204 when session terminated successfully") null | 
 | [] | terminateSession_NonexistentSession_Returns404 | void  |  | @Test @DisplayName("terminateSession returns 404 when session doesn't exist") null | 
 | [] | terminateSession_DifferentUser_Returns403 | void  |  | @Test @DisplayName("terminateSession returns 403 when user doesn't own the session") null | 
 | [] | terminateSession_SessionBelongsToDifferentUser_Returns403 | void  |  | @Test @DisplayName("terminateSession returns 403 when session belongs to different user") null | 

### ActiveSessionsTests

Annotations :🏷️  @ExtendWith(MockitoExtension.class) @MockitoSettings(strictness=LENIENT) @Nested @DisplayName("getUserStatus()") @Nested @DisplayName("isUserOnline()") @Nested @DisplayName("getBatchUserStatus()") @Nested @DisplayName("getLastActivityTime()") @Nested @DisplayName("getSessionCount()") @Nested @DisplayName("getActiveSessions()")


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
 | [] | setUp | void  |  | @BeforeEach null | 
 | [] | returnsOfflineWhenNoSessions | void  |  | @Test @DisplayName("returns OFFLINE when no sessions exist") null | 
 | [] | returnsOfflineWhenSessionsKeyNull | void  |  | @Test @DisplayName("returns OFFLINE when sessions key is null") null | 
 | [] | returnsOnlineWhenActiveRecently | void  |  | @Test @DisplayName("returns ONLINE when session exists and activity is recent") null | 
 | [] | returnsAwayWhenIdleShortTime | void  |  | @Test @DisplayName("returns AWAY when session exists but idle 2-10 minutes") null | 
 | [] | returnsOfflineWhenIdleTooLong | void  |  | @Test @DisplayName("returns OFFLINE when session exists but idle over 10 minutes") null | 
 | [] | returnsOfflineWhenNoActivityRecord | void  |  | @Test @DisplayName("returns OFFLINE when session exists but no activity record") null | 
 | [] | returnsTrueWhenOnline | void  |  | @Test @DisplayName("returns true when user is ONLINE") null | 
 | [] | returnsTrueWhenAway | void  |  | @Test @DisplayName("returns true when user is AWAY") null | 
 | [] | returnsFalseWhenOffline | void  |  | @Test @DisplayName("returns false when user is OFFLINE") null | 
 | [] | returnsStatusForMultipleUsers | void  |  | @Test @DisplayName("returns status for multiple users") null | 
 | [] | returnsTimestampWhenExists | void  |  | @Test @DisplayName("returns timestamp when activity exists") null | 
 | [] | returnsNullWhenNoActivity | void  |  | @Test @DisplayName("returns null when no activity record") null | 
 | [] | returnsCorrectCount | void  |  | @Test @DisplayName("returns correct session count") null | 
 | [] | returnsZeroWhenNoSessions | void  |  | @Test @DisplayName("returns zero when no sessions") null | 
 | [] | returnsSessionIds | void  |  | @Test @DisplayName("returns set of session IDs") null | 
 | [] | returnsEmptySetWhenNoSessions | void  |  | @Test @DisplayName("returns empty set when no sessions") null | 

### UserServiceApplicationTests

Annotations :🏷️  @SpringBootTest


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | contextLoads | void  |  | @Test null | 
