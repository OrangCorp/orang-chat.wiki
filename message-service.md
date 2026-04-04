
### AddParticipantsRequest

🏷️  @Data @AllArgsConstructor @NoArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | Set<UUID> | userIds | @NotEmpty(message="At least one participant is required")  |  | 

### ParticipantInfo

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | id |  |  | 
  | private | Conversation.ConversationType | type |  |  | 
  | private | String | name |  |  | 
  | private | UUID | createdBy |  |  | 
  | private | List<[ParticipantInfo](#participantinfo)> | participants |  |  | 
  | private | LocalDateTime | createdAt |  |  | 
  | private | UUID | userId |  |  | 
  | private | String | role |  |  | 
  | private | LocalDateTime | joinedAt |  |  | 
  | private | UUID | addedBy |  |  | 

### ChatMessageEvent

🏷️  @Data

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | senderId |  |  | 
  | private | UUID | recipientId |  |  | 
  | private | String | content |  |  | 
  | private | LocalDateTime | timestamp |  |  | 
  | private | String | type |  |  | 

### CreateGroupRequest

🏷️  @Data

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | name | @NotBlank(message="Group name cannot be blank")  |  | 
  | private | Set<UUID> | participantIds | @NotEmpty(message="Participants list cannot be empty")  |  | 

### PageRequestDto

🏷️  @Data @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | int | page | @Min(value=0, message="Page number cannot be negative")  |  | 
  | private | int | size | @Min(value=MIN_PAGE_SIZE, message="Page size must be at least " + PaginationConstants.MIN_PAGE_SIZE) @Max(value=MAX_PAGE_SIZE, message="Page size cannot exceed " + PaginationConstants.MAX_PAGE_SIZE)  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | toPageable | Pageable  |  |  | 
 | [public] | toPageable | Pageable  | Sort sort |  | 

### MessagesAroundResponse

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | List<[MessageResponse](#messageresponse)> | messages |  |  | 
  | private | UUID | targetMessageId |  |  | 
  | private | Integer | targetIndex |  |  // * Index of target message in the messages list.      *   ... | 
  | private | Boolean | hasOlderMessages |  |  | 
  | private | Boolean | hasNewerMessages |  |  | 

### MessageSearchResponse

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | id |  |  | 
  | private | UUID | conversationId |  |  | 
  | private | UUID | senderId |  |  | 
  | private | String | content |  |  | 
  | private | String | highlightedContent |  |  | 
  | private | Float | rank |  |  | 
  | private | LocalDateTime | createdAt |  |  | 

### MessageResponse

🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | id |  |  | 
  | private | UUID | conversationId |  |  | 
  | private | UUID | senderId |  |  | 
  | private | String | content |  |  | 
  | private | LocalDateTime | createdAt |  |  | 

### RenameConversationRequest

🏷️  @Data @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | name | @NotBlank(message="Name is required") @Size(max=100, message="Name must be less than 100 characters")  |  | 


================================================================================
📦 ENTITY: com.orang.messageservice.entity.Message → messages
🏷️  @Entity @Table(name="messages") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder

📊 COLUMNS:
|Name | Type | Constraints| 
|------|-------|------|
  | 🔑 id                      | UUID            | PK, GENERATED(UUID)            | 
  |    senderId                | UUID            | NOT NULL                       | 
  |    conversationId          | UUID            | NOT NULL                       | 
  |    content                 | String          | NOT NULL                       | 
  |    createdAt               | LocalDateTime   | READONLY, GENERATED            | 
  |    updatedAt               | LocalDateTime   | NOT NULL, READONLY, GENERATED  | 

🎨 ENUM: com.orang.messageservice.entity.ConversationType
🏷️  @Entity @Table(name="conversations") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
DIRECT
GROUP

🔧 METHODS:
 | [public] | getParticipantIds | Set<UUID>  |  |  | 

🎨 ENUM: com.orang.messageservice.entity.ParticipantRole
🏷️  @Entity @Table(name="conversation_participants") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
MEMBER
ADMIN

🔧 METHODS:
 | [public] | getUserId | UUID  |  |  | 

### ConversationParticipantId

🏷️  @Embeddable @Data @NoArgsConstructor @AllArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private static final | long | serialVersionUID |  |  | 
  | private | UUID | conversationId | @Column(name="conversation_id")  |  | 
  | private | UUID | userId | @Column(name="user_id")  |  | 

### ChatMessageListener

🏷️  @Slf4j @Component @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [MessageService](#messageservice) | messageService |  |  | 
  | private final | [ConversationService](#conversationservice) | conversationService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | receiveMessage | void  | [ChatMessagePayload](shared-library#chatmessagepayload) event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "message.save.queue", durable = "true"), exchange = @Exchange(value = "chat.exchange", type = "topic"), key = "chat.message.sent"))  | 

### MessageServiceApplication

🏷️  @SpringBootApplication

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args |  | 

### ConversationRepository

🏷️  @Repository

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | findByParticipantIdsContaining | List<Conversation>  | @Param("userId") UUID userId | @Query("SELECT c FROM Conversation c " + "JOIN c.participants p " + "WHERE p.id.userId = :userId")  | 
 | [] | findDirectConversationBetween | Optional<Conversation>  | @Param("userId1") UUID userId1, @Param("userId2") UUID userId2 | @Query("SELECT c FROM Conversation c " + "JOIN c.participants p1 " + "JOIN c.participants p2 " + "WHERE c.type = 'DIRECT' " + "AND p1.id.userId = :userId1 " + "AND p2.id.userId = :userId2")  | 

### MessageRepositoryProjection


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | getId | UUID  |  |  | 
 | [] | getConversationId | UUID  |  |  | 
 | [] | getSenderId | UUID  |  |  | 
 | [] | getContent | String  |  |  | 
 | [] | getHighlightedContent | String  |  |  | 
 | [] | getRank | Float  |  |  | 
 | [] | getCreatedAt | LocalDateTime  |  |  | 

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

### GroupEventService

🏷️  @Slf4j @Service @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | RabbitTemplate | rabbitTemplate |  |  | 
  | private static final | String | GROUP_EXCHANGE |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | memberAdded | void  | UUID conversationId, UUID userId, UUID addedBy |  | 
 | [public] | memberRemoved | void  | UUID conversationId, UUID userId, UUID removedBy |  | 
 | [public] | memberLeft | void  | UUID conversationId, UUID userId |  | 
 | [public] | adminPromoted | void  | UUID conversationId, UUID userId, UUID promotedBy |  | 
 | [public] | adminDemoted | void  | UUID conversationId, UUID userId, UUID demotedBy |  | 
 | [public] | groupRenamed | void  | UUID conversationId, String newName, UUID renamedBy |  | 
 | [public] | groupDeleted | void  | UUID conversationId, UUID deletedBy |  | 
 | [private] | publish | void  | String routingKey, Object event |  | 

### MessageService

🏷️  @Service @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | MessageRepository | messageRepository |  |  | 
  | private final | [ConversationRepository](#conversationrepository) | conversationRepository |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | getMessagesForConversation | Page<[MessageResponse](#messageresponse)>  | UUID conversationId, UUID requesterId, Pageable pageable |  | 
 | [public] | saveMessage | void  | UUID conversationId, UUID senderId, String content | @Transactional  | 
 | [private] | toMessageResponse | [MessageResponse](#messageresponse)  | [Message](#message) message |  | 

### MessageSearchService

🏷️  @Service @RequiredArgsConstructor @Slf4j

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | MessageRepository | messageRepository |  |  | 
  | private final | [ConversationService](#conversationservice) | conversationService |  |  | 
  | private static final | int | MIN_QUERY_LENGTH |  |  | 
  | private static final | int | MAX_PAGE_SIZE |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | searchMessages | Page<[MessageSearchResponse](#messagesearchresponse)>  | UUID conversationId, UUID userId, String query, Pageable pageable | @Transactional(readOnly=true)  | 
 | [public] | getMessagesAround | [MessagesAroundResponse](#messagesaroundresponse)  | UUID conversationId, UUID userId, UUID messageId, int numMessages | @Transactional(readOnly=true)  | 
 | [private] | clampPageSize | Pageable  | Pageable pageable |  | 
 | [private] | toMessageSearchResponse | [MessageSearchResponse](#messagesearchresponse)  | [MessageRepositoryProjection](#messagerepositoryprojection) result |  | 
 | [private] | toMessageResponse | [MessageResponse](#messageresponse)  | [Message](#message) message |  | 

### ConversationService

🏷️  @Service @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [ConversationRepository](#conversationrepository) | conversationRepository |  |  | 
  | private final | [GroupEventService](#groupeventservice) | groupEventService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | getConversations | List<ConversationResponse>  | UUID userId |  | 
 | [public] | getOrCreateDirectConversation | ConversationResponse  | UUID userId1, UUID userId2 | @Transactional  | 
 | [public] | createGroupConversation | ConversationResponse  | String name, Set<UUID> participantIds, UUID creatorId | @Transactional  | 
 | [private] | addParticipant | void  | Conversation conversation, UUID userId, ConversationParticipant.ParticipantRole role, UUID addedBy |  | 
 | [public] | addParticipants | ConversationResponse  | UUID conversationId, Set<UUID> userIds, UUID addedBy | @Transactional  | 
 | [private] | toConversationResponse | ConversationResponse  | Conversation conversation |  | 
 | [public] | verifyParticipant | void  | UUID conversationId, UUID userId |  | 
 | [public] | removeParticipant | void  | UUID conversationId, UUID userIdToRemove, UUID requesterId | @Transactional  | 
 | [private] | promoteOldestMemberIfNoAdmins | void  | Conversation conversation |  | 
 | [public] | leaveConversation | void  | UUID conversationId, UUID userId | @Transactional  | 
 | [public] | renameConversation | ConversationResponse  | UUID conversationId, String newName, UUID requesterId | @Transactional  | 
 | [public] | promoteParticipant | ConversationResponse  | UUID conversationId, UUID userIdToPromote, UUID requesterId | @Transactional  | 
 | [public] | demoteParticipant | ConversationResponse  | UUID conversationId, UUID userIdToDemote, UUID requesterId | @Transactional  | 
 | [public] | deleteConversation | void  | UUID conversationId, UUID requesterId | @Transactional  | 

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

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | public static final | String | GROUP_EXCHANGE |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | jsonMessageConverter | MessageConverter  |  | @Bean  | 
 | [public] | groupExchange | TopicExchange  |  | @Bean  | 

### OpenApiConfig

🏷️  @Configuration

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | messageServiceOpenAPI | OpenAPI  |  | @Bean  | 

### SecurityConfig

🏷️  @Configuration @EnableWebSecurity @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [JwtAuthenticationFilter](#jwtauthenticationfilter) | jwtAuthenticationFilter |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | securityFilterChain | SecurityFilterChain  | HttpSecurity http | @Bean  | 

### MessageServiceApplicationTests

🏷️  @SpringBootTest

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | contextLoads | void  |  | @Test  | 
