
AAAAAAAAAAAAAAAAAAAAA

### ChatMessagePayload

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | senderId |  |  | 
  | private | UUID | recipientId |  |  | 
  | private | UUID | conversationId |  |  | 
  | private | String | content |  |  | 
  | private | [MessageType](#messagetype) | type |  |  | 
  | private | LocalDateTime | timestamp | @Builder.Default  |  | 

### ErrorResponse


🎨 ENUM: com.orang.shared.dto.MessageType
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
DIRECT
GROUP
TYPING

### ApiResponse

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | boolean | success |  |  | 
  | private | String | message |  |  | 
  | private | T | data |  |  | 
  | private | LocalDateTime | timestamp |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | success | [ApiResponse](#apiresponse)<T>  | T data |  | 
 | [public, static] | success | [ApiResponse](#apiresponse)<T>  | String message, T data |  | 
 | [public, static] | error | [ApiResponse](#apiresponse)<T>  | String message |  | 

🎨 ENUM: com.orang.shared.presence.UserStatus
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
ONLINE
AWAY
OFFLINE

### PresenceUtils

🏷️  @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | RedisTemplate<String,String> | redisTemplate |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | getUserStatus | [UserStatus](#userstatus)  | String userId |  | 
 | [public] | isUserOnline | boolean  | String userId |  | 
 | [public] | getBatchUserStatus | Map<String,[UserStatus](#userstatus)>  | List<String> userIds |  | 
 | [public] | getLastActivityTime | Long  | String userId |  | 
 | [public] | getActiveSessions | Set<String>  | String userId |  | 
 | [public] | getSessionCount | int  | String userId |  | 
 | [public] | getSessionMetadata | Map<Object,Object>  | String sessionId |  | 

### PresenceConstants


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | public static final | String | USER_SESSIONS_KEY |  |  // Redis key patterns | 
  | public static final | String | USER_LAST_ACTIVITY_KEY |  |  | 
  | public static final | String | SESSION_META_KEY |  |  | 
  | public static final | long | ONLINE_THRESHOLD_SECONDS |  |  // 2 minutes | 
  | public static final | long | AWAY_THRESHOLD_SECONDS |  |  // 10 minutes | 
  | public static final | long | SESSION_TTL_SECONDS |  |  // 15 minutes | 
  | public static final | long | ACTIVITY_TTL_SECONDS |  |  // 15 minutes | 
  | public static final | String | META_USER_ID |  |  // Session metadata fields | 
  | public static final | String | META_CONNECTED_AT |  |  | 
  | public static final | String | META_LAST_ACTIVE_AT |  |  | 
  | public static final | String | META_USER_AGENT |  |  | 
  | public static final | String | META_IP_ADDRESS |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [private] | PresenceConstants |  |  |  | 
 | [public, static] | userSessionsKey | String  | String userId |  | 
 | [public, static] | userLastActivityKey | String  | String userId |  | 
 | [public, static] | sessionMetaKey | String  | String sessionId |  | 

### RabbitMQConstants


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | public static final | String | MESSAGE_EXCHANGE |  |  | 
  | public static final | String | USER_EXCHANGE |  |  | 
  | public static final | String | NOTIFICATION_EXCHANGE |  |  | 
  | public static final | String | MESSAGE_PERSIST_QUEUE |  |  | 
  | public static final | String | MESSAGE_DELIVERY_QUEUE |  |  | 
  | public static final | String | USER_STATUS_QUEUE |  |  | 
  | public static final | String | NOTIFICATION_QUEUE |  |  | 
  | public static final | String | MESSAGE_SENT_KEY |  |  | 
  | public static final | String | MESSAGE_DELIVERED_KEY |  |  | 
  | public static final | String | MESSAGE_READ_KEY |  |  | 
  | public static final | String | USER_ONLINE_KEY |  |  | 
  | public static final | String | USER_OFFLINE_KEY |  |  | 
  | public static final | String | TYPING_INDICATOR_KEY |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [private] | RabbitMQConstants |  |  |  | 

### PaginationConstants


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | public static final | int | DEFAULT_PAGE_NUMBER |  |  | 
  | public static final | int | DEFAULT_PAGE_SIZE |  |  | 
  | public static final | int | MAX_PAGE_SIZE |  |  | 
  | public static final | int | MIN_PAGE_SIZE |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [private] | PaginationConstants |  |  |  | 

🎨 ENUM: com.orang.shared.event.Action
🏷️  @Data @SuperBuilder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode(callSuper=true)
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
PINNED
UNPINNED

### UserRegisteredEvent

🏷️  @Data @NoArgsConstructor @AllArgsConstructor @Builder

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | userId |  |  | 
  | private | String | displayName |  |  | 
  | private | LocalDateTime | timestamp | @Builder.Default  |  | 

### MessageEvent

🏷️  @Data @SuperBuilder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | messageId |  |  | 
  | private | UUID | conversationId |  |  | 
  | private | UUID | triggeredBy |  |  | 
  | private | LocalDateTime | timestamp |  |  | 

### MessageEditedEvent

🏷️  @Data @SuperBuilder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode(callSuper=true)

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | newContent |  |  | 
  | private | LocalDateTime | editedAt |  |  | 

🎨 ENUM: com.orang.shared.event.EventType
🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
MEMBER_ADDED
MEMBER_REMOVED
MEMBER_LEFT
ADMIN_PROMOTED
ADMIN_DEMOTED

### GroupEvent


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | getConversationId | UUID  |  |  | 

🎨 ENUM: com.orang.shared.event.UpdateType
🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
RENAMED
DELETED

### MessageDeletedEvent

🏷️  @Data @SuperBuilder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode(callSuper=true)

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | deletedBy |  |  | 
  | private | LocalDateTime | deletedAt |  |  | 

🎨 ENUM: com.orang.shared.event.Action
🏷️  @Data @SuperBuilder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode(callSuper=true)
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
ADDED
REMOVED
CHANGED

### SharedLibraryApplication

🏷️  @SpringBootApplication

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args |  | 

### ConflictException

🏷️  @ResponseStatus(CONFLICT)

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | ConflictException |  | String message |  | 

### ErrorResponse

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | LocalDateTime | timestamp |  |  | 
  | private | int | status |  |  | 
  | private | String | error |  |  | 
  | private | String | message |  |  | 
  | private | String | path |  |  | 
  | private | Map<String,String> | validationErrors |  |  | 

### BadRequestException


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | BadRequestException |  | String message |  | 

### ResourceNotFoundException


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | ResourceNotFoundException |  | String message |  | 

### ForbiddenException


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | ForbiddenException |  | String message |  | 

### BaseException

🏷️  @Getter

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | HttpStatus | status |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | BaseException |  | String message, HttpStatus status |  | 

### GlobalExceptionHandler

🏷️  @RestControllerAdvice

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private static final | Logger | logger |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | handleBaseException | ResponseEntity<[ErrorResponse](#errorresponse)>  | [BaseException](#baseexception) e, HttpServletRequest request | @ExceptionHandler(BaseException.class)  | 
 | [public] | handleValidationException | ResponseEntity<[ErrorResponse](#errorresponse)>  | MethodArgumentNotValidException e, HttpServletRequest request | @ExceptionHandler(MethodArgumentNotValidException.class)  | 
 | [public] | handleNoResourceFound | ResponseEntity<[ErrorResponse](#errorresponse)>  | NoResourceFoundException e, HttpServletRequest request | @ExceptionHandler(NoResourceFoundException.class)  | 
 | [public] | handleNoHandlerFound | ResponseEntity<[ErrorResponse](#errorresponse)>  | NoHandlerFoundException e, HttpServletRequest request | @ExceptionHandler(NoHandlerFoundException.class)  | 
 | [public] | handleMethodNotSupported | ResponseEntity<[ErrorResponse](#errorresponse)>  | HttpRequestMethodNotSupportedException e, HttpServletRequest request | @ExceptionHandler(HttpRequestMethodNotSupportedException.class)  | 
 | [public] | handleGenericException | ResponseEntity<[ErrorResponse](#errorresponse)>  | Exception e, HttpServletRequest request | @ExceptionHandler(Exception.class)  | 

### UnauthorizedException


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | UnauthorizedException |  | String message |  | 

### JwtUtils


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | SecretKey | secretKey |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | JwtUtils |  | String secretKey |  | 
 | [public] | extractClaims | Optional<Claims>  | String token |  | 
 | [public] | extractUserId | Optional<String>  | String token |  | 
 | [public] | extractEmail | Optional<String>  | String token |  | 

### SharedLibraryApplicationTests

🏷️  @SpringBootTest

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | contextLoads | void  |  | @Test  | 

### JwtUtilsTest


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private static final | String | TEST_SECRET |  |  | 
  | private | [JwtUtils](#jwtutils) | jwtUtils |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | setUp | void  |  | @BeforeEach  | 
 | [] | extractUserId_WithValidToken_ReturnsUserId | void  |  | @Test @DisplayName("extractUserId returns user ID from valid token")  | 
 | [] | extractUserId_WithInvalidToken_ReturnsEmpty | void  |  | @Test @DisplayName("extractUserId returns empty for invalid token")  | 
 | [] | extractUserId_WithExpiredToken_ReturnsEmpty | void  |  | @Test @DisplayName("extractUserId returns empty for expired token")  | 
 | [] | extractUserId_WithWrongSignature_ReturnsEmpty | void  |  | @Test @DisplayName("extractUserId returns empty for token with wrong signature")  | 
 | [] | extractEmail_WithValidToken_ReturnsEmail | void  |  | @Test @DisplayName("extractEmail returns email from valid token")  | 
 | [private] | createExpiredToken | String  | UUID expectedUserId, String mail |  | 
 | [private] | createValidToken | String  | UUID userId, String email |  | 
