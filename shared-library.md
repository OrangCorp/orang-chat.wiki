
### ChatMessagePayload

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | senderId |  |  | 
  | private | UUID | recipientId |  |  | 
  | private | UUID | conversationId |  |  | 
  | private | String | content |  |  | 
  | private | [MessageType](#messagetype) | type |  |  | 
  | private | List<UUID> | attachmentIds |  |  | 
  | private | UUID | replyToMessageId |  |  | 
  | private | LocalDateTime | timestamp | @Builder.Default  |  | 

### ErrorResponse


🎨 ENUM: com.orang.shared.dto.MessageType
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
DIRECT
GROUP
TYPING

### ApiResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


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
 | [public, static] | success | [ApiResponse](#apiresponse)<T>  | T data | null | 
 | [public, static] | success | [ApiResponse](#apiresponse)<T>  | String message, T data | null | 
 | [public, static] | error | [ApiResponse](#apiresponse)<T>  | String message | null | 

🎨 ENUM: com.orang.shared.presence.UserStatus
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
ONLINE
AWAY
OFFLINE

### PresenceUtils

Annotations :🏷️  @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | RedisTemplate<String,String> | redisTemplate |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | getUserStatus | [UserStatus](#userstatus)  | String userId | null | 
 | [public] | isUserOnline | boolean  | String userId | null | 
 | [public] | getBatchUserStatus | Map<String,[UserStatus](#userstatus)>  | List<String> userIds | Can optimize this method by using Redis pipelines | 
 | [public] | getLastActivityTime | Long  | String userId | null | 
 | [public] | getActiveSessions | Set<String>  | String userId | null | 
 | [public] | getSessionCount | int  | String userId | null | 
 | [public] | getSessionMetadata | Map<Object,Object>  | String sessionId | null | 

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
 | [private] | PresenceConstants |  |  | null | 
 | [public, static] | userSessionsKey | String  | String userId | Helper methods for key generation | 
 | [public, static] | userLastActivityKey | String  | String userId | null | 
 | [public, static] | sessionMetaKey | String  | String sessionId | null | 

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
 | [private] | RabbitMQConstants |  |  | null | 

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
 | [private] | PaginationConstants |  |  | null | 

🎨 ENUM: com.orang.shared.event.Action
🏷️  @Data @SuperBuilder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode(callSuper=true)
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
PINNED
UNPINNED

### UserRegisteredEvent

Annotations :🏷️  @Data @NoArgsConstructor @AllArgsConstructor @Builder


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | userId |  |  | 
  | private | String | displayName |  |  | 
  | private | LocalDateTime | timestamp | @Builder.Default  |  | 

### MessageEvent

Annotations :🏷️  @Data @SuperBuilder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | messageId |  |  | 
  | private | UUID | conversationId |  |  | 
  | private | UUID | triggeredBy |  |  | 
  | private | LocalDateTime | timestamp |  |  | 

### MessageEditedEvent

Annotations :🏷️  @Data @SuperBuilder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode(callSuper=true)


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
 | [] | getConversationId | UUID  |  | null | 

### ThumbnailReadyEvent

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | attachmentId |  |  | 
  | private | UUID | conversationId |  |  | 
  | private | UUID | messageId |  |  | 
  | private | String | thumbnailUrl |  |  | 

🎨 ENUM: com.orang.shared.event.UpdateType
🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
RENAMED
DELETED

### MessageSentEvent

Annotations :🏷️  @Data @SuperBuilder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode(callSuper=true)


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | content |  |  | 
  | private | List<UUID> | attachmentIds |  |  | 
  | private | Set<UUID> | participantIds |  |  | 

### MessageDeletedEvent

Annotations :🏷️  @Data @SuperBuilder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode(callSuper=true)


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | deletedBy |  |  | 
  | private | LocalDateTime | deletedAt |  |  | 

### MentionEvent

Annotations :🏷️  @Data @SuperBuilder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode(callSuper=true)


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | mentionedUserId |  |  | 
  | private | String | contentPreview |  |  | 

🎨 ENUM: com.orang.shared.event.Action
🏷️  @Data @SuperBuilder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode(callSuper=true)
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
ADDED
REMOVED
CHANGED

### SharedLibraryApplication

Annotations :🏷️  @SpringBootApplication


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args | null | 

### TooManyRequestsException


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | TooManyRequestsException |  | String message | null | 

### ConflictException

Annotations :🏷️  @ResponseStatus(CONFLICT)


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | ConflictException |  | String message | null | 

### ErrorResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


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
 | [public] | BadRequestException |  | String message | null | 

### ResourceNotFoundException


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | ResourceNotFoundException |  | String message | null | 

### ForbiddenException


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | ForbiddenException |  | String message | null | 

### BaseException

Annotations :🏷️  @Getter


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | HttpStatus | status |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | BaseException |  | String message, HttpStatus status | null | 

### GlobalExceptionHandler

Annotations :🏷️  @RestControllerAdvice


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private static final | Logger | logger |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | handleBaseException | ResponseEntity<[ErrorResponse](#errorresponse)>  | [BaseException](#baseexception) e, HttpServletRequest request | @ExceptionHandler(BaseException.class) null | 
 | [public] | handleValidationException | ResponseEntity<[ErrorResponse](#errorresponse)>  | MethodArgumentNotValidException e, HttpServletRequest request | @ExceptionHandler(MethodArgumentNotValidException.class) null | 
 | [public] | handleNoResourceFound | ResponseEntity<[ErrorResponse](#errorresponse)>  | NoResourceFoundException e, HttpServletRequest request | @ExceptionHandler(NoResourceFoundException.class) null | 
 | [public] | handleNoHandlerFound | ResponseEntity<[ErrorResponse](#errorresponse)>  | NoHandlerFoundException e, HttpServletRequest request | @ExceptionHandler(NoHandlerFoundException.class) null | 
 | [public] | handleMethodNotSupported | ResponseEntity<[ErrorResponse](#errorresponse)>  | HttpRequestMethodNotSupportedException e, HttpServletRequest request | @ExceptionHandler(HttpRequestMethodNotSupportedException.class) null | 
 | [public] | handleGenericException | ResponseEntity<[ErrorResponse](#errorresponse)>  | Exception e, HttpServletRequest request | @ExceptionHandler(Exception.class) null | 

### UnauthorizedException


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | UnauthorizedException |  | String message | null | 

### JwtUtils


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | SecretKey | secretKey |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | JwtUtils |  | String secretKey | null | 
 | [public] | extractClaims | Optional<Claims>  | String token | null | 
 | [public] | extractUserId | Optional<String>  | String token | null | 
 | [public] | extractEmail | Optional<String>  | String token | null | 

### SharedLibraryApplicationTests

Annotations :🏷️  @SpringBootTest


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | contextLoads | void  |  | @Test null | 

### JwtUtilsTest


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private static final | String | TEST_SECRET |  |  | 
  | private | [JwtUtils](#jwtutils) | jwtUtils |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | setUp | void  |  | @BeforeEach null | 
 | [] | extractUserId_WithValidToken_ReturnsUserId | void  |  | @Test @DisplayName("extractUserId returns user ID from valid token") null | 
 | [] | extractUserId_WithInvalidToken_ReturnsEmpty | void  |  | @Test @DisplayName("extractUserId returns empty for invalid token") null | 
 | [] | extractUserId_WithExpiredToken_ReturnsEmpty | void  |  | @Test @DisplayName("extractUserId returns empty for expired token") null | 
 | [] | extractUserId_WithWrongSignature_ReturnsEmpty | void  |  | @Test @DisplayName("extractUserId returns empty for token with wrong signature") null | 
 | [] | extractEmail_WithValidToken_ReturnsEmail | void  |  | @Test @DisplayName("extractEmail returns email from valid token") null | 
 | [private] | createExpiredToken | String  | UUID expectedUserId, String mail | null | 
 | [private] | createValidToken | String  | UUID userId, String email | null | 
