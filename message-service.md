
### AttachmentCleanupJob

Annotations :🏷️  @Component @RequiredArgsConstructor @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | AttachmentRepository | attachmentRepository |  |  | 
  | private final | [FileStorageService](#filestorageservice) | fileStorageService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | cleanupExpiredAttachments | void  |  | @Scheduled(cron="0 0 2 * * *") @Transactional Permanently deletes attachments that were soft-deleted 30+ days ago. * Runs daily at 2 AM server time. | 
 | [public] | cleanupOrphanedAttachments | void  |  | @Scheduled(cron="0 0 3 * * *") @Transactional Deletes orphaned attachments (uploaded but never linked to a message). * Runs daily at 3 AM server time. | 

### ThumbnailRetryJob

Annotations :🏷️  @Component @RequiredArgsConstructor @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | AttachmentRepository | attachmentRepository |  |  | 
  | private final | [ThumbnailService](#thumbnailservice) | thumbnailService |  |  | 
  | private static final | int | RETRY_BACKOFF_MINUTES |  |  | 
  | private static final | int | MAX_RETRIES_PER_RUN |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | retryFailedThumbnails | void  |  | @Scheduled(cron="0 */30 * * * *") @Transactional Retries failed thumbnail generations every 30 minutes. * Only retries attachments that: * - Failed at least once * - Have less than 3 attempts * - Last attempt was more than 30 minutes ago * * Processes max 20 attachments per run to prevent resource spikes. | 

### AddParticipantsRequest

Annotations :🏷️  @Data @AllArgsConstructor @NoArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | Set<UUID> | userIds | @NotEmpty(message="At least one participant is required")  |  | 

### ParticipantInfo

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor @Data @Builder @NoArgsConstructor @AllArgsConstructor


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

### ReactionCountProjection


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | getReactionType | [ReactionType](#reactiontype)  |  | null | 
 | [] | getCount | Long  |  | null | 

### ChatMessageEvent

Annotations :🏷️  @Data


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | senderId |  |  | 
  | private | UUID | recipientId |  |  | 
  | private | String | content |  |  | 
  | private | LocalDateTime | timestamp |  |  | 
  | private | String | type |  |  | 

### PinnedMessagesResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | conversationId |  |  | 
  | private | List<UUID> | pinnedMessageIds |  |  | 
  | private | int | count |  |  | 

### CreateGroupRequest

Annotations :🏷️  @Data


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | name | @NotBlank(message="Group name cannot be blank")  |  | 
  | private | Set<UUID> | participantIds | @NotEmpty(message="Participants list cannot be empty")  |  | 

### DownloadUrlResponse

Annotations :🏷️  @Data @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | url |  |  | 
  | private | int | expiresInSeconds |  |  | 

### PageRequestDto

Annotations :🏷️  @Data @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | int | page | @Min(value=0, message="Page number cannot be negative")  |  | 
  | private | int | size | @Min(value=MIN_PAGE_SIZE, message="Page size must be at least " + PaginationConstants.MIN_PAGE_SIZE) @Max(value=MAX_PAGE_SIZE, message="Page size cannot exceed " + PaginationConstants.MAX_PAGE_SIZE)  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | toPageable | Pageable  |  | null | 
 | [public] | toPageable | Pageable  | Sort sort | null | 

### CreateMessageRequest

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | conversationId | @NotNull(message="Conversation ID is required")  |  | 
  | private | String | content | @NotBlank(message="Message content cannot be empty")  |  | 
  | private | List<UUID> | attachmentIds |  |  | 
  | private | UUID | replyToMessageId |  |  | 

### MessagesAroundResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | List<MessageResponse> | messages |  |  | 
  | private | UUID | targetMessageId |  |  | 
  | private | Integer | targetIndex |  |  // * Index of target message in the messages list.      *   ... | 
  | private | Boolean | hasOlderMessages |  |  | 
  | private | Boolean | hasNewerMessages |  |  | 

### MessageSearchResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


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

### AttachmentResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | id |  |  | 
  | private | UUID | conversationId |  |  | 
  | private | UUID | uploaderId |  |  | 
  | private | UUID | messageId |  |  | 
  | private | String | fileName |  |  | 
  | private | String | contentType |  |  | 
  | private | Long | fileSize |  |  | 
  | private | String | fileType |  |  | 
  | private | LocalDateTime | uploadedAt |  |  | 
  | private | boolean | thumbnailAvailable |  |  | 
  | private | String | thumbnailUrl |  |  | 

### ReplyPreview

Annotations :🏷️  @Data @Builder @Data @Builder @Data @Builder


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | id |  |  | 
  | private | UUID | conversationId |  |  | 
  | private | UUID | senderId |  |  | 
  | private | String | content |  |  | 
  | private | LocalDateTime | createdAt |  |  | 
  | private | boolean | edited |  |  | 
  | private | LocalDateTime | editedAt |  |  | 
  | private | boolean | deleted |  |  | 
  | private | LocalDateTime | deletedAt |  |  | 
  | private | List<AttachmentInfo> | attachments |  |  | 
  | private | [ReplyPreview](#replypreview) | replyTo |  |  | 
  | private | List<UUID> | mentionedUserIds |  |  | 
  | private | UUID | id |  |  | 
  | private | String | fileName |  |  | 
  | private | String | contentType |  |  | 
  | private | Long | fileSize |  |  | 
  | private | [FileType](#filetype) | fileType |  |  | 
  | private | String | downloadUrl |  |  | 
  | private | boolean | thumbnailAvailable |  |  | 
  | private | String | thumbnailUrl |  |  | 
  | private | UUID | messageId |  |  | 
  | private | UUID | senderId |  |  | 
  | private | String | contentPreview |  |  | 
  | private | boolean | deleted |  |  | 

### RenameConversationRequest

Annotations :🏷️  @Data @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | name | @NotBlank(message="Name is required") @Size(max=100, message="Name must be less than 100 characters")  |  | 

### EditMessageRequest

Annotations :🏷️  @Data @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | content | @NotBlank(message="Content cannot be blank") @Size(max=2000, message="Content cannot exceed 2000 characters")  |  | 

### ReadReceiptResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | conversationId |  |  | 
  | private | UUID | lastReadMessageId |  |  | 
  | private | long | unreadCount |  |  | 


================================================================================
📦 ENTITY: com.orang.messageservice.entity.MessageMention → message_mentions
🏷️  @Entity @Table(name="message_mentions") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder

📊 COLUMNS:
|Name | Type | Constraints| 
|------|-------|------|
  | 🔑 id                      | UUID            | PK, GENERATED(UUID)            | 
  |    message_id              | UUID            | NOT NULL                       | 
  |    conversation_id         | UUID            | NOT NULL                       | 
  |    mentioned_user_id       | UUID            | NOT NULL                       | 
  |    created_at              | LocalDateTime   | NOT NULL, READONLY, GENERATED  | 

### ReadReceiptId

Annotations :🏷️  @Embeddable @Getter @Setter @Builder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | userId | @Column(name="user_id")  |  | 
  | private | UUID | conversationId | @Column(name="conversation_id")  |  | 


================================================================================
📦 ENTITY: com.orang.messageservice.entity.Message → messages
🏷️  @Entity @Table(name="messages") @Getter @Setter @Builder @NoArgsConstructor @AllArgsConstructor

📊 COLUMNS:
|Name | Type | Constraints| 
|------|-------|------|
  | 🔑 id                      | UUID            | PK, GENERATED(UUID)            | 
  |    conversation_id         | UUID            | NOT NULL                       | 
  |    sender_id               | UUID            | NOT NULL                       | 
  |    content                 | String          | NOT NULL                       | 
  |    attachments             | List<Attachment> |                                | 
  |    created_at              | LocalDateTime   | NOT NULL, READONLY, GENERATED  | 
  |    updated_at              | LocalDateTime   | NOT NULL, READONLY, GENERATED  | 
  |    edited_at               | LocalDateTime   |                                | 
  |    deleted_at              | LocalDateTime   |                                | 
  |    deleted_by              | UUID            |                                | 
  |    reply_to_message_id     | UUID            |                                | 

🎨 ENUM: com.orang.messageservice.entity.ConversationType
🏷️  @Entity @Table(name="conversations") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
DIRECT
GROUP

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | getParticipantIds | Set<UUID>  |  | null | 
 | [protected] | onCreate | void  |  | @PrePersist null | 

🎨 ENUM: com.orang.messageservice.entity.FileType
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
IMAGE
VIDEO
DOCUMENT
AUDIO

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | FileType |  | Set<String> allowedMimeTypes | null | 
 | [public] | supports | boolean  | String mimeType | null | 
 | [public, static] | fromMimeType | Optional<[FileType](#filetype)>  | String mimeType | null | 
 | [public, static] | isSupported | boolean  | String mimeType | null | 

🎨 ENUM: com.orang.messageservice.entity.ParticipantRole
🏷️  @Entity @Table(name="conversation_participants") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
MEMBER
ADMIN

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | getUserId | UUID  |  | null | 


================================================================================
📦 ENTITY: com.orang.messageservice.entity.ReadReceipt → read_receipts
🏷️  @Entity @Table(name="read_receipts") @Getter @Setter @Builder @NoArgsConstructor @AllArgsConstructor

📊 COLUMNS:
|Name | Type | Constraints| 
|------|-------|------|
  |    id                      | ReadReceiptId   |                                | 
  |    last_read_message_id    | UUID            | NOT NULL                       | 
  |    read_at                 | LocalDateTime   | NOT NULL                       | 

### ConversationParticipantId

Annotations :🏷️  @Embeddable @Getter @Setter @Builder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | conversationId | @Column(name="conversation_id")  |  | 
  | private | UUID | userId | @Column(name="user_id")  |  | 

🎨 ENUM: com.orang.messageservice.entity.ReactionType
🏷️  @Getter
--------------------------------------------------------------------------------

📋 CONSTANTS:
 
LIKE
HEART
LAUGH
WOW
SAD
ANGRY
ORANG

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | ReactionType |  | String emoji | null | 


================================================================================
📦 ENTITY: com.orang.messageservice.entity.MessageReaction → message_reactions
🏷️  @Entity @Table(name="message_reactions") @Getter @Setter @Builder @NoArgsConstructor @AllArgsConstructor

📊 COLUMNS:
|Name | Type | Constraints| 
|------|-------|------|
  | 🔑 id                      | UUID            | PK, GENERATED(UUID)            | 
  |    message_id              | UUID            | NOT NULL                       | 
  |    user_id                 | UUID            | NOT NULL                       | 
  |    reaction_type           | ReactionType    | NOT NULL                       | 
  |    created_at              | LocalDateTime   | NOT NULL, READONLY, GENERATED  | 


================================================================================
📦 ENTITY: com.orang.messageservice.entity.Attachment → attachments
🏷️  @Entity @Table(name="attachments") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder

📊 COLUMNS:
|Name | Type | Constraints| 
|------|-------|------|
  | 🔑 id                      | UUID            | PK, GENERATED(UUID)            | 
  |    version                 | Long            | NOT NULL                       | 
  |    conversation_id         | UUID            | NOT NULL                       | 
  |    uploader_id             | UUID            | NOT NULL                       | 
  |    message_id              | UUID            |                                | 
  |    file_name               | String          | NOT NULL                       | 
  |    content_type            | String          | NOT NULL                       | 
  |    file_size               | Long            | NOT NULL                       | 
  |    storage_key             | String          | NOT NULL, UNIQUE               | 
  |    thumbnail_storage_key   | String          |                                | 
  |    thumbnail_generated     | Boolean         |                                | 
  |    thumbnail_attempts      | Integer         |                                | 
  |    thumbnail_last_attempt  | LocalDateTime   |                                | 
  |    thumbnail_error         | String          |                                | 
  |    uploaded_at             | LocalDateTime   | NOT NULL, READONLY, GENERATED  | 
  |    deleted_at              | LocalDateTime   |                                | 
  |    permanently_deleted_at  | LocalDateTime   |                                | 


================================================================================
📦 ENTITY: com.orang.messageservice.entity.PinnedMessage → pinned_messages
🏷️  @Entity @Table(name="pinned_messages") @Getter @Setter @Builder @NoArgsConstructor @AllArgsConstructor

📊 COLUMNS:
|Name | Type | Constraints| 
|------|-------|------|
  | 🔑 id                      | UUID            | PK, GENERATED(UUID)            | 
  |    conversation_id         | UUID            | NOT NULL                       | 
  |    message_id              | UUID            | NOT NULL                       | 
  |    pinned_by               | UUID            | NOT NULL                       | 
  |    pinned_at               | LocalDateTime   | NOT NULL, READONLY, GENERATED  | 

### ChatMessageListener

Annotations :🏷️  @Slf4j @Component @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [MessageService](#messageservice) | messageService |  |  | 
  | private final | [ConversationService](#conversationservice) | conversationService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | receiveMessage | void  | [ChatMessagePayload](shared-library#chatmessagepayload) event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "message.save.queue", durable = "true"), exchange = @Exchange(value = "chat.exchange", type = "topic"), key = "chat.message.sent")) null | 

### ThumbnailEventListener

Annotations :🏷️  @Component @RequiredArgsConstructor @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [ThumbnailService](#thumbnailservice) | thumbnailService |  |  | 
  | private final | AttachmentRepository | attachmentRepository |  |  | 
  | private final | RabbitTemplate | rabbitTemplate |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | handleThumbnailRequest | void  | [ThumbnailRequestedEvent](#thumbnailrequestedevent) event | @RabbitListener(queues=THUMBNAIL_QUEUE) @Transactional null | 

### MessageServiceApplication

Annotations :🏷️  @SpringBootApplication @EnableScheduling @EnableRetry


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args | null | 

### MessageMapper

Annotations :🏷️  @Component @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | MessageRepository | messageRepository |  |  | 
  | private final | [MessageMentionRepository](#messagementionrepository) | messageMentionRepository |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | toMessageResponse | MessageResponse  | [Message](#message) message | null | 
 | [private] | buildPreview | String  | [Message](#message) original | null | 
 | [private] | toAttachmentInfoList | List<MessageResponse.AttachmentInfo>  | List<[Attachment](#attachment)> attachments | null | 
 | [private] | toAttachmentInfo | MessageResponse.AttachmentInfo  | [Attachment](#attachment) attachment | null | 

### MessageMentionRepository

Annotations :🏷️  @Repository


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | findMentionedUserIdsByMessageId | List<UUID>  | @Param("messageId") UUID messageId | @Query("SELECT m.mentionedUserId FROM MessageMention m WHERE m.messageId = :messageId") null | 
 | [] | findByMessageIdIn | List<[MessageMention](#messagemention)>  | Collection<UUID> messageIds | null | 
 | [] | deleteByMessageId | void  | UUID messageId | null | 

### ReadReceiptRepository

Annotations :🏷️  @Repository


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | findByIdUserId | List<[ReadReceipt](#readreceipt)>  | UUID userId | null | 
 | [] | findByIdConversationId | List<[ReadReceipt](#readreceipt)>  | UUID conversationId | null | 

### ConversationRepository

Annotations :🏷️  @Repository


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | findByParticipantIdsContaining | List<Conversation>  | @Param("userId") UUID userId | @Query("SELECT c FROM Conversation c " + "JOIN c.participants p " + "WHERE p.id.userId = :userId") null | 
 | [] | findDirectConversationBetween | Optional<Conversation>  | @Param("userId1") UUID userId1, @Param("userId2") UUID userId2 | @Query("SELECT c FROM Conversation c " + "JOIN c.participants p1 " + "JOIN c.participants p2 " + "WHERE c.type = 'DIRECT' " + "AND p1.id.userId = :userId1 " + "AND p2.id.userId = :userId2") null | 

### PinnedMessageRepository

Annotations :🏷️  @Repository


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | findByConversationIdOrderByPinnedAtDesc | List<[PinnedMessage](#pinnedmessage)>  | UUID conversationId | null | 
 | [] | findByConversationIdAndMessageId | Optional<[PinnedMessage](#pinnedmessage)>  | UUID conversationId, UUID messageId | null | 
 | [] | existsByConversationIdAndMessageId | boolean  | UUID conversationId, UUID messageId | null | 
 | [] | countByConversationId | long  | UUID conversationId | null | 

### MessageRepositoryProjection


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | getId | UUID  |  | null | 
 | [] | getConversationId | UUID  |  | null | 
 | [] | getSenderId | UUID  |  | null | 
 | [] | getContent | String  |  | null | 
 | [] | getHighlightedContent | String  |  | null | 
 | [] | getRank | Float  |  | null | 
 | [] | getCreatedAt | LocalDateTime  |  | null | 

### ThumbnailService

Annotations :🏷️  @Service @RequiredArgsConstructor @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [FileStorageService](#filestorageservice) | fileStorageService |  |  | 
  | private final | RabbitTemplate | rabbitTemplate |  |  | 
  | private | int | thumbnailWidth | @Value("${thumbnail.width:200}")  |  | 
  | private | int | thumbnailHeight | @Value("${thumbnail.height:200}")  |  | 
  | private | double | thumbnailQuality | @Value("${thumbnail.quality:0.8}")  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | supportsFileType | boolean  | [FileType](#filetype) fileType | null | 
 | [public] | requestThumbnailGeneration | void  | [Attachment](#attachment) attachment | Requests async thumbnail generation for an attachment. * Does nothing if the file type is not supported. | 
 | [public] | generateAndUploadThumbnail | String  | String originalStorageKey, UUID conversationId, UUID attachmentId | @Retryable(retryFor={ IOException.class }, maxAttempts=3, backoff=@Backoff(delay = 1000, multiplier = 2)) Downloads original image, generates thumbnail, uploads result. * Retries up to 3 times with exponential backoff on failure. | 
 | [public] | recoverThumbnailGeneration | String  | IOException e, String originalStorageKey, UUID conversationId, UUID attachmentId | @Recover null | 
 | [private] | buildThumbnailPath | String  | UUID conversationId, UUID attachmentId | null | 

### ReadReceiptService

Annotations :🏷️  @Slf4j @Service @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [ReadReceiptRepository](#readreceiptrepository) | readReceiptRepository |  |  | 
  | private final | MessageRepository | messageRepository |  |  | 
  | private final | [ConversationService](#conversationservice) | conversationService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | markAsRead | void  | UUID userId, UUID conversationId, UUID messageId | @Transactional null | 
 | [public] | getUnreadCount | long  | UUID userId, UUID conversationId | null | 
 | [public] | getLastReadMessageId | Optional<UUID>  | UUID userId, UUID conversationId | null | 

### MentionParserService

Annotations :🏷️  @Service @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private static final | Pattern | MENTION_PATTERN |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | extractMentions | Set<UUID>  | String content | null | 
 | [public] | validateMentions | Set<UUID>  | Set<UUID> mentionedIds, Set<UUID> participantIds | null | 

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

### FileStorageService


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | uploadFile | String  | InputStream inputStream, String fileName, String contentType, long fileSize, String storagePath | null | 
 | [] | generatePresignedDownloadUrl | String  | String storageKey, Duration duration | null | 
 | [] | downloadFile | InputStream  | String storageKey | null | 
 | [] | deleteFile | void  | String storageKey | null | 
 | [] | fileExists | boolean  | String storageKey | null | 

### GroupEventService

Annotations :🏷️  @Slf4j @Service @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | RabbitTemplate | rabbitTemplate |  |  | 
  | private static final | String | GROUP_EXCHANGE |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | memberAdded | void  | UUID conversationId, UUID userId, UUID addedBy | null | 
 | [public] | memberRemoved | void  | UUID conversationId, UUID userId, UUID removedBy | null | 
 | [public] | memberLeft | void  | UUID conversationId, UUID userId | null | 
 | [public] | adminPromoted | void  | UUID conversationId, UUID userId, UUID promotedBy | null | 
 | [public] | adminDemoted | void  | UUID conversationId, UUID userId, UUID demotedBy | null | 
 | [public] | groupRenamed | void  | UUID conversationId, String newName, UUID renamedBy | null | 
 | [public] | groupDeleted | void  | UUID conversationId, UUID deletedBy | null | 
 | [private] | publish | void  | String routingKey, Object event | null | 

### MessageService

Annotations :🏷️  @Slf4j @Service @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | MessageRepository | messageRepository |  |  | 
  | private final | [ConversationRepository](#conversationrepository) | conversationRepository |  |  | 
  | private final | [ConversationService](#conversationservice) | conversationService |  |  | 
  | private final | [MessageMapper](#messagemapper) | messageMapper |  |  | 
  | private final | [MessageEventPublisher](#messageeventpublisher) | messageEventPublisher |  |  | 
  | private final | [AttachmentService](#attachmentservice) | attachmentService |  |  | 
  | private final | [MentionParserService](#mentionparserservice) | mentionParserService |  |  | 
  | private final | [MessageMentionRepository](#messagementionrepository) | messageMentionRepository |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | getMessagesForConversation | Page<MessageResponse>  | UUID conversationId, UUID requesterId, Pageable pageable | @Transactional(readOnly=true) null | 
 | [public] | saveMessage | MessageResponse  | UUID conversationId, UUID senderId, String content, List<UUID> attachmentIds, UUID replyToMessageId | @Transactional null | 
 | [public] | editMessage | MessageResponse  | UUID messageId, UUID userId, String newContent | @Transactional null | 
 | [public] | deleteMessage | void  | UUID messageId, UUID userId | @Transactional null | 
 | [private] | processMentions | void  | [Message](#message) message, Set<UUID> participantIds | null | 

### MinioFileStorageService

Annotations :🏷️  @Service @Primary @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | MinioClient | minioClient |  |  | 
  | private final | MinioClient | externalMinioClient |  |  | 
  | private | String | endpoint | @Value("${minio.endpoint}")  |  | 
  | private | String | externalEndpoint | @Value("${minio.external-endpoint}")  |  | 
  | private | String | bucketName | @Value("${minio.bucket-name}")  |  | 
  | private | String | downloadMode | @Value("${minio.download-mode:backend}")  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | MinioFileStorageService |  | MinioClient minioClient, @Qualifier("externalMinioClient") MinioClient externalMinioClient | null | 
 | [public] | uploadFile | String  | InputStream inputStream, String fileName, String contentType, long fileSize, String storagePath | @Override null | 
 | [public] | generatePresignedDownloadUrl | String  | String storageKey, Duration expiry | @Override null | 
 | [public] | downloadFile | InputStream  | String storageKey | @Override null | 
 | [public] | deleteFile | void  | String storageKey | @Override null | 
 | [public] | fileExists | boolean  | String storageKey | @Override null | 

### PinnedMessageService

Annotations :🏷️  @Slf4j @Service @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [PinnedMessageRepository](#pinnedmessagerepository) | pinnedMessageRepository |  |  | 
  | private final | MessageRepository | messageRepository |  |  | 
  | private final | [ConversationService](#conversationservice) | conversationService |  |  | 
  | private final | [MessageEventPublisher](#messageeventpublisher) | messageEventPublisher |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | pinMessage | void  | UUID conversationId, UUID messageId, UUID userId | @Transactional null | 
 | [public] | unpinMessage | void  | UUID conversationId, UUID messageId, UUID userId | @Transactional null | 
 | [public] | getPinnedMessageIds | List<UUID>  | UUID conversationId, UUID userId | null | 
 | [public] | isPinned | boolean  | UUID conversationId, UUID messageId | null | 

### MessageEventPublisher

Annotations :🏷️  @Slf4j @Service @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | RabbitTemplate | rabbitTemplate |  |  | 
  | private static final | String | EXCHANGE |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | publishMessageEdited | void  | UUID messageId, UUID conversationId, UUID userId, String newContent, LocalDateTime editedAt | null | 
 | [public] | publishMessageDeleted | void  | UUID messageId, UUID conversationId, UUID deletedBy, LocalDateTime deletedAt | null | 
 | [public] | publishReactionChanged | void  | UUID messageId, UUID conversationId, UUID userId, MessageReactionEvent.Action action, [ReactionType](#reactiontype) reactionType, Map<[ReactionType](#reactiontype),Long> currentCounts, UUID messageAuthorId | null | 
 | [public] | publishMessagePinChanged | void  | UUID messageId, UUID conversationId, UUID userId, MessagePinnedEvent.Action action | null | 
 | [public] | publishMessageSent | void  | UUID messageId, UUID conversationId, UUID senderId, String content, List<UUID> attachmentIds, Set<UUID> participantIds | null | 
 | [public] | publishMentionEvent | void  | UUID messageId, UUID conversationId, UUID senderId, UUID mentionedUserId, String contentPreview | null | 

### MessageSearchService

Annotations :🏷️  @Service @RequiredArgsConstructor @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | MessageRepository | messageRepository |  |  | 
  | private final | [ConversationService](#conversationservice) | conversationService |  |  | 
  | private final | [MessageMapper](#messagemapper) | messageMapper |  |  | 
  | private static final | int | MIN_QUERY_LENGTH |  |  | 
  | private static final | int | MAX_PAGE_SIZE |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | searchMessages | Page<[MessageSearchResponse](#messagesearchresponse)>  | UUID conversationId, UUID userId, String query, Pageable pageable | @Transactional(readOnly=true) null | 
 | [public] | getMessagesAround | [MessagesAroundResponse](#messagesaroundresponse)  | UUID conversationId, UUID userId, UUID messageId, int numMessages | @Transactional(readOnly=true) null | 
 | [private] | clampPageSize | Pageable  | Pageable pageable | null | 
 | [private] | toMessageSearchResponse | [MessageSearchResponse](#messagesearchresponse)  | [MessageRepositoryProjection](#messagerepositoryprojection) result | null | 

### ConversationService

Annotations :🏷️  @Service @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [ConversationRepository](#conversationrepository) | conversationRepository |  |  | 
  | private final | [GroupEventService](#groupeventservice) | groupEventService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | getConversations | List<ConversationResponse>  | UUID userId | null | 
 | [public] | getOrCreateDirectConversation | ConversationResponse  | UUID userId1, UUID userId2 | @Transactional null | 
 | [public] | createGroupConversation | ConversationResponse  | String name, Set<UUID> participantIds, UUID creatorId | @Transactional null | 
 | [private] | addParticipant | void  | Conversation conversation, UUID userId, ConversationParticipant.ParticipantRole role, UUID addedBy | null | 
 | [public] | addParticipants | ConversationResponse  | UUID conversationId, Set<UUID> userIds, UUID addedBy | @Transactional null | 
 | [private] | toConversationResponse | ConversationResponse  | Conversation conversation | null | 
 | [public] | verifyParticipant | void  | UUID conversationId, UUID userId | null | 
 | [public] | removeParticipant | void  | UUID conversationId, UUID userIdToRemove, UUID requesterId | @Transactional null | 
 | [private] | promoteOldestMemberIfNoAdmins | void  | Conversation conversation | null | 
 | [public] | leaveConversation | void  | UUID conversationId, UUID userId | @Transactional null | 
 | [public] | renameConversation | ConversationResponse  | UUID conversationId, String newName, UUID requesterId | @Transactional null | 
 | [public] | promoteParticipant | ConversationResponse  | UUID conversationId, UUID userIdToPromote, UUID requesterId | @Transactional null | 
 | [public] | demoteParticipant | ConversationResponse  | UUID conversationId, UUID userIdToDemote, UUID requesterId | @Transactional null | 
 | [public] | deleteConversation | void  | UUID conversationId, UUID requesterId | @Transactional null | 
 | [public] | isAdmin | boolean  | UUID conversationId, UUID userId | null | 

### AttachmentService

Annotations :🏷️  @Service @RequiredArgsConstructor @Slf4j @Transactional


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | AttachmentRepository | attachmentRepository |  |  | 
  | private final | [FileStorageService](#filestorageservice) | fileStorageService |  |  | 
  | private final | [ConversationService](#conversationservice) | conversationService |  |  | 
  | private final | [ThumbnailService](#thumbnailservice) | thumbnailService |  |  | 
  | private | String | downloadMode | @Value("${minio.download-mode:backend}")  |  | 
  | private static final | long | MAX_FILE_SIZE |  |  // 50 MB | 
  | private static final | Duration | DOWNLOAD_URL_EXPIRY |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | uploadAttachment | [Attachment](#attachment)  | MultipartFile file, UUID conversationId, UUID uploaderId | null | 
 | [public] | getDownloadUrl | String  | UUID attachmentId | @Transactional(readOnly=true) null | 
 | [public] | getDownloadUrl | String  | UUID attachmentId, UUID userId | @Transactional(readOnly=true) null | 
 | [public] | downloadAttachment | InputStream  | UUID attachmentId, UUID userId | @Transactional(readOnly=true) null | 
 | [public] | getAttachment | [Attachment](#attachment)  | UUID attachmentId, UUID userId | @Transactional(readOnly=true) null | 
 | [public] | softDeleteAttachment | void  | UUID attachmentId, UUID userId | null | 
 | [public] | linkAttachmentsToMessage | void  | List<UUID> attachmentIds, UUID messageId, UUID userId | @Transactional null | 
 | [public] | getAttachmentsForMessage | List<[Attachment](#attachment)>  | UUID messageId | @Transactional(readOnly=true) null | 
 | [private] | findAttachmentOrThrow | [Attachment](#attachment)  | UUID attachmentId | null | 
 | [private] | buildStoragePath | String  | UUID conversationId, UUID attachmentId, String fileName | null | 
 | [private] | sanitizeFilename | String  | String fileName | null | 
 | [private] | validateFile | void  | MultipartFile file | null | 

### ReactionService

Annotations :🏷️  @Slf4j @Service @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | MessageReactionRepository | reactionRepository |  |  | 
  | private final | MessageRepository | messageRepository |  |  | 
  | private final | [ConversationService](#conversationservice) | conversationService |  |  | 
  | private final | [MessageEventPublisher](#messageeventpublisher) | messageEventPublisher |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | toggleReaction | Map<[ReactionType](#reactiontype),Long>  | UUID messageId, UUID userId, [ReactionType](#reactiontype) reactionType | @Transactional null | 
 | [public] | getReactionCounts | Map<[ReactionType](#reactiontype),Long>  | UUID messageId | null | 
 | [public] | getReactionType | Optional<[ReactionType](#reactiontype)>  | UUID messageId, UUID userId | null | 

### MinioConfig

Annotations :🏷️  @Configuration @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | endpoint | @Value("${minio.endpoint}")  |  | 
  | private | String | accessKey | @Value("${minio.access-key}")  |  | 
  | private | String | secretKey | @Value("${minio.secret-key}")  |  | 
  | private | String | bucketName | @Value("${minio.bucket-name}")  |  | 
  | private | String | externalEndpoint | @Value("${minio.external-endpoint}")  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | minioClient | MinioClient  |  | @Bean @Primary null | 
 | [public] | externalMinioClient | MinioClient  |  | @Bean @Qualifier("externalMinioClient") null | 
 | [private] | ensureBucketExists | void  | MinioClient client | null | 

### JwtAuthenticationFilter

Annotations :🏷️  @Slf4j @Component @RequiredArgsConstructor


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


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | public static final | String | GROUP_EXCHANGE |  |  | 
  | public static final | String | CHAT_EXCHANGE |  |  | 
  | public static final | String | THUMBNAIL_QUEUE |  |  // Thumbnail processing | 
  | public static final | String | THUMBNAIL_ROUTING_KEY |  |  | 
  | public static final | String | THUMBNAIL_READY_ROUTING_KEY |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | jsonMessageConverter | MessageConverter  |  | @Bean null | 
 | [public] | groupExchange | TopicExchange  |  | @Bean null | 
 | [public] | chatExchange | TopicExchange  |  | @Bean null | 
 | [public] | thumbnailQueue | Queue  |  | @Bean null | 
 | [public] | thumbnailBinding | Binding  | Queue thumbnailQueue, TopicExchange chatExchange | @Bean null | 

### OpenApiConfig

Annotations :🏷️  @Configuration


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | messageServiceOpenAPI | OpenAPI  |  | @Bean null | 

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

### ThumbnailRequestedEvent

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | attachmentId |  |  | 
  | private | UUID | conversationId |  |  | 
  | private | String | storageKey |  |  | 
  | private | [FileType](#filetype) | fileType |  |  | 

### MessageServiceApplicationTests

Annotations :🏷️  @SpringBootTest


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | contextLoads | void  |  | @Test null | 
