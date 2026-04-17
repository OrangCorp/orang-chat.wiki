
### ChatServiceApplication

Annotations :🏷️  @SpringBootApplication @ComponentScan(basePackages={ "com.orang.chatservice", "com.orang.shared.exception" })


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args | null | 

🎮 CONTROLLER: com.orang.chatservice.controller.PresenceController
🏷️  @Controller @RequiredArgsConstructor @Slf4j

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   WS→ /presence.heartbeat | handleHeartbeat | void  | Principal userPrincipal, StompHeaderAccessor accessor | null | 

🎮 CONTROLLER: com.orang.chatservice.controller.ChatController
🏷️  @Slf4j @Controller @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   WS→ /chat.send | processMessage | void  | @Payload [ChatMessagePayload](shared-library#chatmessagepayload) message | null | 

🔧 INTERNAL METHODS:
 | [private] | shouldRouteToGroupTopic | boolean  | [ChatMessagePayload](shared-library#chatmessagepayload) message | null | 
 | [private] | isValidPayload | boolean  | [ChatMessagePayload](shared-library#chatmessagepayload) message | null | 

### MessageEventListener

Annotations :🏷️  @Slf4j @Component @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | SimpMessagingTemplate | messagingTemplate |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | handleMessageEdited | void  | [MessageEditedEvent](shared-library#messageeditedevent) event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "message.edited.queue", durable = "true"), exchange = @Exchange(value = "chat.exchange", type = "topic"), key = "message.edited")) null | 
 | [public] | handleMessageDeleted | void  | [MessageDeletedEvent](shared-library#messagedeletedevent) event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "message.deleted.queue", durable = "true"), exchange = @Exchange(value = "chat.exchange", type = "topic"), key = "message.deleted")) null | 
 | [public] | handleMessageReaction | void  | MessageReactionEvent event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "message.reaction.queue", durable = "true"), exchange = @Exchange(value = "chat.exchange", type = "topic"), key = "message.reaction")) null | 
 | [public] | handleMessagePin | void  | MessagePinnedEvent event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "message.pin.queue", durable = "true"), exchange = @Exchange(value = "chat.exchange", type = "topic"), key = "message.pin")) null | 

### WebSocketEventListener

Annotations :🏷️  @Component @Slf4j @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [PresenceService](#presenceservice) | presenceService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | handleWebSocketConnectListener | void  | SessionConnectedEvent event | @EventListener null | 
 | [public] | handleWebSocketDisconnectListener | void  | SessionDisconnectEvent event | @EventListener null | 

### GroupEventListener

Annotations :🏷️  @Slf4j @Component @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | SimpMessagingTemplate | messagingTemplate |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | handleGroupEvent | void  | [GroupEvent](shared-library#groupevent) event | @RabbitListener(queues="chat.group.events") null | 

### ThumbnailReadyListener

Annotations :🏷️  @Component @RequiredArgsConstructor @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | SimpMessagingTemplate | messagingTemplate |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | handleThumbnailReady | void  | [ThumbnailReadyEvent](shared-library#thumbnailreadyevent) event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "attachment.thumbnail.ready.queue", durable = "true"), exchange = @Exchange(value = "chat.exchange", type = "topic"), key = "attachment.thumbnail.ready")) null | 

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

### PresenceService

Annotations :🏷️  @Service @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | RedisTemplate<String,String> | redisTemplate |  |  | 
  | private final | [PresenceUtils](shared-library#presenceutils) | presenceUtils |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | PresenceService |  | RedisTemplate<String,String> redisTemplate | null | 
 | [public] | addSession | void  | String userId, String sessionId, Map<String,String> metadata | null | 
 | [public] | removeSession | void  | String userId, String sessionId | null | 
 | [public] | updateLastActivity | void  | String userId | null | 
 | [public] | refreshSession | void  | String userId, String sessionId | null | 
 | [public] | terminateSession | boolean  | String sessionId | null | 
 | [public] | getUserStatus | [UserStatus](shared-library#userstatus)  | String userId | null | 
 | [public] | isUserOnline | boolean  | String userId | null | 
 | [public] | getLastActivityTime | Long  | String userId | null | 
 | [public] | getActiveSessions | Set<String>  | String userId | null | 
 | [public] | getSessionCount | int  | String userId | null | 
 | [public] | getSessionMetadata | Map<Object,Object>  | String sessionId | null | 
 | [public] | getBatchUserStatus | Map<String,[UserStatus](shared-library#userstatus)>  | List<String> userIds | null | 

### RabbitMQConfig

Annotations :🏷️  @Configuration


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | jsonMessageConverter | MessageConverter  |  | @Bean null | 
 | [public] | groupExchange | TopicExchange  |  | @Bean null | 
 | [public] | groupEventsQueue | Queue  |  | @Bean null | 
 | [public] | groupEventsBinding | Binding  | TopicExchange groupExchange, Queue groupEventsQueue | @Bean null | 

### WebSocketSecurityConfig

Annotations :🏷️  @Configuration @RequiredArgsConstructor @Order(Ordered.HIGHEST_PRECEDENCE + 99)


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [JwtService](#jwtservice) | jwtService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | configureClientInboundChannel | void  | ChannelRegistration registration | @Override null | 
 | [public] | preSend | [Message](message-service#message)<?>  | @NonNull [Message](message-service#message)<?> message, @NonNull MessageChannel channel | @Override null | 

### WebSocketConfig

Annotations :🏷️  @Configuration @EnableWebSocketMessageBroker


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | rabbitHost | @Value("${spring.rabbitmq.host}")  |  | 
  | private | String | rabbitUser | @Value("${spring.rabbitmq.username}")  |  | 
  | private | String | rabbitPassword | @Value("${spring.rabbitmq.password}")  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | registerStompEndpoints | void  | StompEndpointRegistry registry | @Override null | 
 | [public] | configureMessageBroker | void  | MessageBrokerRegistry registry | null | 

### SecurityConfig

Annotations :🏷️  @Configuration @EnableWebSecurity


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | securityFilterChain | SecurityFilterChain  | HttpSecurity http | @Bean null | 

🎮 CONTROLLER: com.orang.notificationservice.controller.PushSubscriptionController [/api/push]
🏷️  @RestController @RequestMapping("/api/push") @RequiredArgsConstructor @Slf4j

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→ /api/push/vapid-public-key | getVapidPublicKey | ResponseEntity<[VapidKeyResponse](#vapidkeyresponse)>  |  | null | 
 |   POST→ /api/push/subscribe | subscribe | ResponseEntity<[PushSubscriptionResponse](#pushsubscriptionresponse)>  | @Valid @RequestBody SubscribeRequest request, @AuthenticationPrincipal String userId, @RequestHeader(value="User-Agent", required=false) String userAgent | null | 
 |   DELETE→ /api/push/unsubscribe | unsubscribe | ResponseEntity<Void>  | @RequestParam String endpoint, @AuthenticationPrincipal String userId | null | 
 |   GET→ /api/push/subscriptions | getSubscriptions | ResponseEntity<List<[PushSubscriptionResponse](#pushsubscriptionresponse)>>  | @AuthenticationPrincipal String userId | null | 

🎮 CONTROLLER: com.orang.notificationservice.controller.NotificationPreferencesController [/api/conversations/{conversationId}/notifications]
🏷️  @RestController @RequestMapping("/api/conversations/{conversationId}/notifications") @RequiredArgsConstructor @Slf4j

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/conversations/{conversationId}/notifications/mute | mute | ResponseEntity<Void>  | @PathVariable UUID conversationId, @RequestBody(required=false) [MuteRequest](#muterequest) request, @AuthenticationPrincipal String userId | null | 
 |   POST→ /api/conversations/{conversationId}/notifications/unmute | unmute | ResponseEntity<Void>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String userId | null | 
 |   GET→  | getPreferences | ResponseEntity<[NotificationPreferencesResponse](#notificationpreferencesresponse)>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String userId | null | 

### MuteRequest

Annotations :🏷️  @Data @NoArgsConstructor @AllArgsConstructor @Builder


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | LocalDateTime | until |  |  | 

### SubscriptionKeys

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | endpoint | @NotBlank(message="Endpoint is required")  |  | 
  | private | [SubscriptionKeys](#subscriptionkeys) | keys | @NotNull(message="Keys are required") @Valid  |  | 
  | private | Long | expirationTime |  |  | 
  | private | String | p256dh | @NotBlank(message="p256dh key is required")  |  | 
  | private | String | auth | @NotBlank(message="auth key is required")  |  | 

### NotificationPreferencesResponse

Annotations :🏷️  @Data @Builder @AllArgsConstructor @NoArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | conversationId |  |  | 
  | private | boolean | muted |  |  | 
  | private | LocalDateTime | mutedUntil |  |  | 

### VapidKeyResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | publicKey |  |  | 

### NotificationData

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor @JsonInclude(NON_NULL) @Data @Builder @NoArgsConstructor @AllArgsConstructor @JsonInclude(NON_NULL)


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | title |  |  | 
  | private | String | body |  |  | 
  | private | String | icon |  |  | 
  | private | String | badge |  |  | 
  | private | String | tag |  |  | 
  | private | Boolean | requireInteraction |  |  | 
  | private | [NotificationData](#notificationdata) | data |  |  | 
  | private | String | type |  |  | 
  | private | UUID | conversationId |  |  | 
  | private | UUID | messageId |  |  | 
  | private | String | url |  |  | 

### PushSubscriptionResponse

Annotations :🏷️  @Data @Builder @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | id |  |  | 
  | private | String | endpoint |  |  | 
  | private | LocalDateTime | createdAt |  |  | 
  | private | LocalDateTime | expiresAt |  |  | 
  | private | String | userAgent |  |  | 


================================================================================
📦 ENTITY: com.orang.notificationservice.entity.NotificationPreferences → notification_preferences
🏷️  @Entity @Table(name="notification_preferences") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder

📊 COLUMNS:
|Name | Type | Constraints| 
|------|-------|------|
  |    id                      | NotificationPreferencesId |                                | 
  |    muted                   | boolean         | NOT NULL                       | 
  |    muted_until             | LocalDateTime   |                                | 
  |    updated_at              | LocalDateTime   | READONLY, GENERATED            | 

### NotificationPreferencesId

Annotations :🏷️  @Embeddable @Getter @Setter @NoArgsConstructor @AllArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | userId | @Column(name="user_id")  |  | 
  | private | UUID | conversationId | @Column(name="conversation_id")  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | equals | boolean  | Object o | @Override null | 
 | [public] | hashCode | int  |  | @Override null | 


================================================================================
📦 ENTITY: com.orang.notificationservice.entity.PushSubscription → push_subscriptions
🏷️  @Entity @Table(name="push_subscriptions") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder

📊 COLUMNS:
|Name | Type | Constraints| 
|------|-------|------|
  | 🔑 id                      | UUID            | PK, GENERATED(UUID)            | 
  |    user_id                 | UUID            | NOT NULL                       | 
  |    endpoint                | String          | NOT NULL, UNIQUE               | 
  |    p256dh_key              | String          | NOT NULL                       | 
  |    auth_key                | String          | NOT NULL                       | 
  |    expires_at              | LocalDateTime   |                                | 
  |    created_at              | LocalDateTime   | NOT NULL, READONLY, GENERATED  | 
  |    last_used_at            | LocalDateTime   |                                | 
  |    user_agent              | String          |                                | 

### PushSubscriptionRepository

Annotations :🏷️  @Repository


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | findByUserId | List<[PushSubscription](#pushsubscription)>  | UUID userId | null | 
 | [] | findByEndpoint | Optional<[PushSubscription](#pushsubscription)>  | String endpoint | null | 
 | [] | deleteByEndpoint | void  | String endpoint | null | 

### NotificationPreferencesRepository

Annotations :🏷️  @Repository


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | findByIdUserId | List<[NotificationPreferences](#notificationpreferences)>  | UUID userId | null | 
 | [] | findByIdUserIdAndMutedTrue | List<[NotificationPreferences](#notificationpreferences)>  | UUID userId | null | 

### PushSubscriptionService

Annotations :🏷️  @Service @RequiredArgsConstructor @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [PushSubscriptionRepository](#pushsubscriptionrepository) | pushSubscriptionRepository |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | subscribe | [PushSubscriptionResponse](#pushsubscriptionresponse)  | UUID userId, SubscribeRequest request, String userAgent | null | 
 | [public] | unsubscribe | void  | UUID userId, String endpoint | @Transactional null | 
 | [public] | getSubscriptions | List<[PushSubscriptionResponse](#pushsubscriptionresponse)>  | UUID userId | null | 
 | [public] | getActiveSubscriptions | List<[PushSubscription](#pushsubscription)>  | UUID userId | null | 
 | [private] | isExpired | boolean  | [PushSubscription](#pushsubscription) subscription | null | 
 | [private] | toResponse | [PushSubscriptionResponse](#pushsubscriptionresponse)  | [PushSubscription](#pushsubscription) subscription | null | 
 | [private] | convertExpirationTime | LocalDateTime  | Long expirationTime | null | 

### NotificationPreferencesService

Annotations :🏷️  @Service @RequiredArgsConstructor @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [NotificationPreferencesRepository](#notificationpreferencesrepository) | preferencesRepository |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | mute | void  | UUID userId, UUID conversationId, LocalDateTime until | @Transactional null | 
 | [public] | unmute | void  | UUID userId, UUID conversationId | null | 
 | [public] | isMuted | boolean  | UUID userId, UUID conversationId | @Transactional null | 
 | [public] | getPreferences | [NotificationPreferencesResponse](#notificationpreferencesresponse)  | UUID userId, UUID conversationId | null | 
 | [public] | getMutedConversations | List<UUID>  | UUID userId | null | 

### JwtService

Annotations :🏷️  @Service


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [JwtUtils](shared-library#jwtutils) | jwtUtils |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | JwtService |  | @Value("${jwt.secret}") String secret | null | 
 | [public] | extractUserId | UUID  | String token | null | 
 | [public] | isTokenValid | boolean  | String token | null | 

### WebPushService

Annotations :🏷️  @Service @RequiredArgsConstructor @Slf4j

Comment:
 * Service for sending web push notifications.
 *
 * Handles:
 * - Sending notifications to individual users
 * - Sending to conversation participants (with mute filtering)
 * - Handling push service responses (success, expired, error)
 

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | PushService | pushService |  |  | 
  | private final | [PushSubscriptionRepository](#pushsubscriptionrepository) | subscriptionRepository |  |  | 
  | private final | [NotificationPreferencesService](#notificationpreferencesservice) | preferencesService |  |  | 
  | private final | ObjectMapper | objectMapper |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | sendToUser | void  | UUID userId, NotificationPayload payload | @Async null | 
 | [public] | sendToConversation | void  | UUID conversationId, Set<UUID> participantIds, UUID senderId, NotificationPayload payload | @Async null | 
 | [private] | sendToSubscription | void  | [PushSubscription](#pushsubscription) subscription, String payload | null | 
 | [private] | toJson | String  | NotificationPayload payload | null | 
 | [private] | truncateEndpoint | String  | String endpoint | null | 

### NotificationServiceApplication

Annotations :🏷️  @SpringBootApplication @ComponentScan(basePackages={ "com.orang.notificationservice", "com.orang.shared.exception" })


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args | null | 

### AsyncConfig

Annotations :🏷️  @Configuration @EnableAsync @Slf4j


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | getAsyncExecutor | Executor  |  | @Override null | 

### JwtAuthenticationFilter

Annotations :🏷️  @Slf4j @Component @RequiredArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [JwtService](chat-service#jwtservice) | jwtService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [protected] | doFilterInternal | void  | @NonNull HttpServletRequest request, @NonNull HttpServletResponse response, @NonNull FilterChain filterChain | @Override null | 

### RabbitMQConfig

Annotations :🏷️  @Configuration @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | public static final | String | MENTION_NOTIFICATION_QUEUE |  |  | 
  | public static final | String | MENTION_ROUTING_KEY |  |  | 
  | public static final | String | CHAT_EXCHANGE |  |  // Exchanges (must match what publishers use) | 
  | public static final | String | GROUP_EXCHANGE |  |  | 
  | public static final | String | MESSAGE_NOTIFICATION_QUEUE |  |  // Queue names (our own queues for notification service) | 
  | public static final | String | REACTION_NOTIFICATION_QUEUE |  |  | 
  | public static final | String | MEMBER_ADDED_NOTIFICATION_QUEUE |  |  | 
  | public static final | String | MESSAGE_SENT_ROUTING_KEY |  |  // Routing keys (must match what publishers use!) | 
  | public static final | String | REACTION_ROUTING_KEY |  |  | 
  | public static final | String | MEMBER_ADDED_ROUTING_KEY |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | jsonMessageConverter | MessageConverter  |  | @Bean null | 
 | [public] | rabbitTemplate | RabbitTemplate  | ConnectionFactory connectionFactory | @Bean null | 
 | [public] | rabbitListenerContainerFactory | SimpleRabbitListenerContainerFactory  | ConnectionFactory connectionFactory | @Bean null | 
 | [public] | chatExchange | TopicExchange  |  | @Bean null | 
 | [public] | groupExchange | TopicExchange  |  | @Bean null | 
 | [public] | messageNotificationQueue | Queue  |  | @Bean null | 
 | [public] | reactionNotificationQueue | Queue  |  | @Bean null | 
 | [public] | memberAddedNotificationQueue | Queue  |  | @Bean null | 
 | [public] | mentionNotificationQueue | Queue  |  | @Bean null | 
 | [public] | messageNotificationBinding | Binding  |  | @Bean null | 
 | [public] | reactionNotificationBinding | Binding  |  | @Bean null | 
 | [public] | memberAddedNotificationBinding | Binding  |  | @Bean null | 
 | [public] | mentionNotificationBinding | Binding  |  | @Bean null | 

### OpenApiConfig

Annotations :🏷️  @Configuration


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | notificationServiceOpenAPI | OpenAPI  |  | @Bean null | 

### SecurityConfig

Annotations :🏷️  @Configuration @EnableWebSecurity @RequiredArgsConstructor

Comment:
 * Security configuration for the Notification Service.
 *
 * Configures:
 * - JWT authentication filter
 * - Public vs protected endpoints
 * - Stateless session (no cookies)
 

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [JwtAuthenticationFilter](#jwtauthenticationfilter) | jwtAuthenticationFilter |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | securityFilterChain | SecurityFilterChain  | HttpSecurity http | @Bean null | 

### WebPushConfig

Annotations :🏷️  @Configuration @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | vapidPublicKey | @Value("${web-push.vapid.public-key}")  |  | 
  | private | String | vapidPrivateKey | @Value("${web-push.vapid.private-key}")  |  | 
  | private | String | vapidSubject | @Value("${web-push.vapid.subject}")  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | init | void  |  | @PostConstruct null | 
 | [public] | pushService | PushService  |  | @Bean null | 
 | [public] | vapidPublicKey | String  |  | @Bean null | 

### AuthServiceApplication

Annotations :🏷️  @SpringBootApplication @ComponentScan(basePackages={ "com.orang.authservice", "com.orang.shared.exception" }) @EnableScheduling


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args | null | 

### UnverifiedAccountCleanupJob

Annotations :🏷️  @Component @RequiredArgsConstructor @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [UserRepository](#userrepository) | userRepository |  |  | 
  | private | int | unverifiedAccountTtlDays | @Value("${app.verification.unverified-account-ttl-days}")  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | cleanupUnverifiedAccounts | void  |  | @Scheduled(cron="0 0 2 * * *") @Transactional null | 

🎮 CONTROLLER: com.orang.authservice.controller.AuthController [/api/auth]
🏷️  @RestController @RequestMapping("/api/auth") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/auth/register | register | ResponseEntity<[RegistrationResponse](#registrationresponse)>  | @Valid @RequestBody [RegisterRequest](#registerrequest) request | null | 
 |   POST→ /api/auth/login | login | ResponseEntity<[AuthResponse](#authresponse)>  | @Valid @RequestBody [LoginRequest](#loginrequest) request | null | 
 |   POST→ /api/auth/logout | logout | ResponseEntity<Void>  | @RequestHeader("Authorization") String authHeader | null | 
 |   POST→ /api/auth/refresh | refreshToken | ResponseEntity<[AuthResponse](#authresponse)>  | @Valid @RequestBody [RefreshRequest](#refreshrequest) refreshToken | null | 
 |   POST→ /api/auth/verify-email | verifyEmail | ResponseEntity<[AuthResponse](#authresponse)>  | @Valid @RequestBody [VerifyEmailRequest](#verifyemailrequest) request | null | 
 |   POST→ /api/auth/resend-verification | resendVerification | ResponseEntity<Void>  | @Valid @RequestBody [ResendVerificationRequest](#resendverificationrequest) request | null | 
 |   POST→ /api/auth/forgot-password | forgotPassword | ResponseEntity<Void>  | @Valid @RequestBody [ForgotPasswordRequest](#forgotpasswordrequest) request | null | 
 |   GET→ /api/auth/reset-password/validate | validateResetToken | ResponseEntity<Void>  | @RequestParam String token | null | 
 |   POST→ /api/auth/reset-password | resetPassword | ResponseEntity<Void>  | @Valid @RequestBody [ResetPasswordRequest](#resetpasswordrequest) request | null | 

### ForgotPasswordRequest

Annotations :🏷️  @Data


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | email | @NotBlank @Email  |  | 

### RegisterRequest

Annotations :🏷️  @Data


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | email | @NotBlank(message="Email is required") @Email(message="Invalid email format") @Size(min=5, max=100, message="Email must be between 5 and 100 characters long")  |  | 
  | private | String | password | @NotBlank(message="Password is required") @Size(min=8, message="Password must be at least 8 characters long")  |  | 
  | private | String | displayName | @NotBlank(message="Display name is required") @Size(min=2, max=50, message="Display name must be between 2 and 50 characters")  |  | 

### VerifyEmailRequest

Annotations :🏷️  @Data


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | email | @NotBlank @Email  |  | 
  | private | String | code | @NotBlank @Pattern(regexp="\\d{6}", message="Code must be exactly 6 digits")  |  | 

### ResendVerificationRequest

Annotations :🏷️  @Data


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | email | @NotBlank @Email  |  | 

### RefreshRequest

Annotations :🏷️  @Data @AllArgsConstructor @NoArgsConstructor


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | refreshToken | @NotBlank(message="Refresh token is required")  |  | 

### ResetPasswordRequest

Annotations :🏷️  @Data


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | token | @NotBlank  |  | 
  | private | String | newPassword | @NotBlank @Size(min=8, message="Password must be at least 8 characters")  |  | 

### RegistrationResponse

Annotations :🏷️  @Data @AllArgsConstructor @NoArgsConstructor @Builder


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | userId |  |  | 
  | private | String | email |  |  | 
  | private | String | displayName |  |  | 
  | private | boolean | emailVerified |  |  | 

### AuthResponse

Annotations :🏷️  @Data @AllArgsConstructor @NoArgsConstructor @Builder


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | UUID | userId |  |  | 
  | private | String | email |  |  | 
  | private | String | displayName |  |  | 
  | private | String | accessToken |  |  | 
  | private | String | refreshToken |  |  | 
  | private | String | tokenType |  |  | 
  | private | long | expiresIn |  |  | 
  | private | boolean | emailVerified |  |  | 

### LoginRequest

Annotations :🏷️  @Data


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | email | @NotBlank(message="Email is required") @Email(message="Invalid email format") @Size(min=5, max=100)  |  | 
  | private | String | password | @NotBlank(message="Password is required")  |  | 


================================================================================
📦 ENTITY: com.orang.authservice.entity.User → users
🏷️  @Entity @Table(name="users") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder

📊 COLUMNS:
|Name | Type | Constraints| 
|------|-------|------|
  | 🔑 id                      | UUID            | PK, GENERATED(UUID)            | 
  |    email                   | String          | NOT NULL, UNIQUE               | 
  |    passwordHash            | String          | NOT NULL                       | 
  |    displayName             | String          | NOT NULL, READONLY             | 
  |    email_verified          | boolean         | NOT NULL                       | 
  |    createdAt               | LocalDateTime   | READONLY, GENERATED            | 
  |    updatedAt               | LocalDateTime   | READONLY, GENERATED            | 

### UserRepository

Annotations :🏷️  @Repository


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | findByEmail | Optional<[User](#user)>  | @Param("email") String email | @Query("SELECT u FROM User u WHERE LOWER(u.email) = LOWER(:email)") null | 
 | [] | existsByEmail | boolean  | @Param("email") String email | @Query("SELECT COUNT(u) > 0 FROM User u WHERE LOWER(u.email) = LOWER(:email)") null | 
 | [] | findByEmailVerifiedFalseAndCreatedAtBefore | List<[User](#user)>  | LocalDateTime cutoff | null | 

### JwtService

Annotations :🏷️  @Service


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | SecretKey | secretKey |  |  | 
  | private final | long | expiration |  |  | 
  | private final | long | refreshExpiration |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | JwtService |  | @Value("${jwt.secret}") String secretKey, @Value("${jwt.expiration}") long expiration, @Value("${jwt.refresh-expiration}") long refreshExpiration | null | 
 | [public] | generateToken | String  | UUID userId, String email | null | 
 | [public] | generateRefreshToken | String  | UUID userId | null | 
 | [public] | validateToken | Claims  | String token | null | 
 | [public] | extractUserId | UUID  | String token | null | 
 | [public] | extractEmail | String  | String token | null | 
 | [public] | extractTokenId | String  | String token | null | 
 | [public] | isRefreshToken | boolean  | String token | null | 
 | [public] | isAccessToken | boolean  | String token | null | 

### AuthService

Annotations :🏷️  @Service @RequiredArgsConstructor @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [UserRepository](#userrepository) | userRepository |  |  | 
  | private final | PasswordEncoder | passwordEncoder |  |  | 
  | private final | [JwtService](chat-service#jwtservice) | jwtService |  |  | 
  | private final | RabbitTemplate | rabbitTemplate |  |  | 
  | private final | RedisTemplate<String,String> | redisTemplate |  |  | 
  | private final | [EmailTokenService](#emailtokenservice) | emailTokenService |  |  | 
  | private final | [EmailService](#emailservice) | emailService |  |  | 
  | private | long | jwtExpiration | @Value("${jwt.expiration}")  |  | 
  | private | long | refreshExpiration | @Value("${jwt.refresh-expiration}")  |  | 
  | private | String | passwordResetBaseUrl | @Value("${app.password-reset.reset-url}")  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | register | [RegistrationResponse](#registrationresponse)  | [RegisterRequest](#registerrequest) registerRequest | @Transactional null | 
 | [private] | buildPendingVerificationResponse | [RegistrationResponse](#registrationresponse)  | [User](#user) user | null | 
 | [public] | login | [AuthResponse](#authresponse)  | [LoginRequest](#loginrequest) loginRequest | null | 
 | [public] | verifyEmail | [AuthResponse](#authresponse)  | [VerifyEmailRequest](#verifyemailrequest) request | @Transactional null | 
 | [public] | resendVerification | void  | String email | null | 
 | [public] | requestPasswordReset | void  | String email | null | 
 | [public] | validateResetToken | void  | String token | null | 
 | [public] | resetPassword | void  | String token, String newPassword | @Transactional null | 
 | [public] | refreshToken | [AuthResponse](#authresponse)  | [RefreshRequest](#refreshrequest) request | null | 
 | [private] | publishUserRegisteredEventAfterCommit | void  | [UserRegisteredEvent](shared-library#userregisteredevent) userEvent | null | 
 | [public] | afterCommit | void  |  | @Override null | 
 | [private] | buildAuthResponse | [AuthResponse](#authresponse)  | [User](#user) user, String accessToken, String refreshToken | null | 
 | [private] | isUserBlacklisted | boolean  | UUID userId | null | 
 | [private] | markTokenAsUsed | boolean  | String tokenId, UUID userId, long ttlSeconds | null | 
 | [public] | blacklistUser | void  | UUID userId, long ttlSeconds | null | 
 | [public] | removeUserFromBlacklist | void  | UUID userId | null | 

### EmailTokenService

Annotations :🏷️  @Service @RequiredArgsConstructor @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | RedisTemplate<String,String> | redisTemplate |  |  | 
  | private final | Environment | environment |  |  | 
  | private final | SecureRandom | secureRandom |  |  | 
  | private static final | String | DEV_CODE |  |  | 
  | private | long | codeExpiryMinutes | @Value("${app.verification.code-expiry-minutes}")  |  | 
  | private | long | resendCooldownSeconds | @Value("${app.verification.resend-cooldown-seconds}")  |  | 
  | private | int | maxAttempts | @Value("${app.verification.max-attempts}")  |  | 
  | private | long | resetTokenExpiryHours | @Value("${app.password-reset.token-expiry-hours}")  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [private] | isDevProfile | boolean  |  | null | 
 | [private] | verificationCodeKey | String  | String email | null | 
 | [private] | verificationAttemptsKey | String  | String email | null | 
 | [private] | verificationCooldownKey | String  | String email | null | 
 | [private] | resetTokenKey | String  | String token | null | 
 | [public] | generateVerificationCode | String  | String email | null | 
 | [public] | verifyCode | boolean  | String email, String submittedCode | null | 
 | [public] | isOnCooldown | boolean  | String email | null | 
 | [public] | generateResetToken | String  | String email | null | 
 | [public] | validateResetToken | String  | String token | null | 
 | [public] | invalidateResetToken | void  | String token | null | 

### EmailService

Annotations :🏷️  @Service @RequiredArgsConstructor @Slf4j


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | JavaMailSender | mailSender |  |  | 
  | private final | SpringTemplateEngine | templateEngine |  |  | 
  | private | String | fromAddress | @Value("${app.mail.from}")  |  | 
  | private | String | fromName | @Value("${app.mail.from-name}")  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | sendEmail | void  | String to, String subject, String templateName, Map<String,Object> variables | null | 
 | [public] | sendVerificationEmail | void  | String to, String displayName, String code | null | 
 | [public] | sendPasswordResetEmail | void  | String to, String displayName, String resetUrl | null | 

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
 | [public] | authServiceOpenAPI | OpenAPI  |  | @Bean null | 

### SecurityConfig

Annotations :🏷️  @Configuration @EnableWebSecurity


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | passwordEncoder | PasswordEncoder  |  | @Bean null | 
 | [public] | securityFilterChain | SecurityFilterChain  | HttpSecurity http | @Bean null | 

### RedisConfig

Annotations :🏷️  @Configuration


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | redisTemplate | RedisTemplate<String,String>  | RedisConnectionFactory connectionFactory | @Bean null | 

### JwtServiceTest


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | [JwtService](chat-service#jwtservice) | jwtService |  |  | 
  | private final | long | accessTokenExpiration |  |  | 
  | private final | long | refreshTokenExpiration |  |  | 
  | private final | String | secretKey |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | setUp | void  |  | @BeforeEach null | 
 | [] | shouldGenerateValidAccessToken | void  |  | @Test null | 
 | [] | shouldGenerateValidRefreshToken | void  |  | @Test null | 
 | [] | shouldExtractUserIdCorrectly | void  |  | @Test null | 
 | [] | shouldIdentifyAccessTokenCorrectly | void  |  | @Test null | 
 | [] | shouldIdentifyRefreshTokenCorrectly | void  |  | @Test null | 
 | [] | shouldRejectInvalidTokens | void  |  | @Test null | 
 | [] | shouldRejectExpiredTokens | void  |  | @Test null | 
 | [] | shouldGenerateRefreshTokenWithJti | void  |  | @Test null | 
 | [] | shouldGenerateUniqueJtiForEachToken | void  |  | @Test null | 

### RefreshTests

Annotations :🏷️  @ExtendWith(MockitoExtension.class) @MockitoSettings(strictness=LENIENT) @Nested @DisplayName("Login Tests") @Nested @DisplayName("Register Tests") @Nested @DisplayName("Verify Email Tests") @Nested @DisplayName("Refresh Token Tests")


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | [UserRepository](#userrepository) | userRepository | @Mock  |  | 
  | private | PasswordEncoder | passwordEncoder | @Mock  |  | 
  | private | RabbitTemplate | rabbitTemplate | @Mock  |  | 
  | private | [JwtService](chat-service#jwtservice) | jwtService | @Mock  |  | 
  | private | [EmailTokenService](#emailtokenservice) | emailTokenService | @Mock  |  | 
  | private | [EmailService](#emailservice) | emailService | @Mock  |  | 
  | private | RedisTemplate<String,String> | redisTemplate | @Mock  |  | 
  | private | ValueOperations<String,String> | valueOperations | @Mock  |  | 
  | private | [AuthService](#authservice) | authService | @InjectMocks  |  | 
  | private | [User](#user) | testUser |  |  | 
  | private | [LoginRequest](#loginrequest) | loginRequest |  |  | 
  | private | [RegisterRequest](#registerrequest) | registerRequest |  |  | 
  | private | [VerifyEmailRequest](#verifyemailrequest) | request |  |  | 
  | private | [RefreshRequest](#refreshrequest) | refreshRequest |  |  | 
  | private final | String | validRefreshToken |  |  | 
  | private final | String | tokenId |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | setUp | void  |  | @BeforeEach null | 
 | [] | setUp | void  |  | @BeforeEach null | 
 | [] | login_WithValidCredentials_ReturnsAuthResponse | void  |  | @Test @DisplayName("returns auth response with both tokens for valid credentials") null | 
 | [] | login_WithNonExistentEmail_ThrowsUnauthorizedException | void  |  | @Test @DisplayName("throws UnauthorizedException for non-existent email") null | 
 | [] | login_WithWrongPassword_ThrowsUnauthorizedException | void  |  | @Test @DisplayName("throws UnauthorizedException for wrong password") null | 
 | [] | login_WithUnverifiedEmail_ThrowsForbiddenException | void  |  | @Test @DisplayName("throws ForbiddenException for unverified email") null | 
 | [] | setUp | void  |  | @BeforeEach null | 
 | [] | register_WithValidData_SavesUserAndSendsVerificationEmail | void  |  | @Test @DisplayName("saves user and sends verification email") null | 
 | [] | register_WithDuplicateEmail_ThrowsBadRequestException | void  |  | @Test @DisplayName("throws BadRequestException for duplicate email") null | 
 | [] | setUp | void  |  | @BeforeEach null | 
 | [] | verifyEmail_WithValidCode_ReturnsAuthResponse | void  |  | @Test @DisplayName("verifies email and returns tokens") null | 
 | [] | verifyEmail_WithMissingUser_ThrowsResourceNotFoundException | void  |  | @Test @DisplayName("throws ResourceNotFoundException for missing user") null | 
 | [] | verifyEmail_WithAlreadyVerifiedUser_ThrowsBadRequestException | void  |  | @Test @DisplayName("throws BadRequestException when user already verified") null | 
 | [] | verifyEmail_WithInvalidCode_ThrowsBadRequestException | void  |  | @Test @DisplayName("throws BadRequestException for invalid code") null | 
 | [] | resendVerification_WithUnverifiedUser_SendsVerificationEmail | void  |  | @Test @DisplayName("resendVerification sends code for unverified user") null | 
 | [] | resendVerification_WithMissingUser_DoesNothing | void  |  | @Test @DisplayName("resendVerification does nothing when user missing") null | 
 | [] | requestPasswordReset_WithVerifiedUser_SendsPasswordResetEmail | void  |  | @Test @DisplayName("requestPasswordReset sends email for verified user") null | 
 | [] | requestPasswordReset_WithUnverifiedUser_DoesNothing | void  |  | @Test @DisplayName("requestPasswordReset does nothing for unverified user") null | 
 | [] | validateResetToken_DelegatesToEmailTokenService | void  |  | @Test @DisplayName("validateResetToken delegates to token service") null | 
 | [] | resetPassword_WithValidToken_UpdatesPasswordAndInvalidatesToken | void  |  | @Test @DisplayName("resetPassword updates hash and invalidates token") null | 
 | [] | resetPassword_WithMissingUser_ThrowsBadRequestException | void  |  | @Test @DisplayName("resetPassword throws BadRequestException for missing user") null | 
 | [] | blacklistUser_StoresRedisKeyWithTtl | void  |  | @Test @DisplayName("blacklistUser stores key in Redis") null | 
 | [] | removeUserFromBlacklist_DeletesRedisKey | void  |  | @Test @DisplayName("removeUserFromBlacklist deletes key") null | 
 | [] | setUp | void  |  | @BeforeEach null | 
 | [] | refresh_WithValidRefreshToken_ReturnsNewTokens | void  |  | @Test @DisplayName("returns new tokens for valid refresh token") null | 
 | [] | refresh_WithInvalidToken_ThrowsUnauthorizedException | void  |  | @Test @DisplayName("throws UnauthorizedException for invalid token") null | 
 | [] | refresh_WithAccessToken_ThrowsUnauthorizedException | void  |  | @Test @DisplayName("throws UnauthorizedException when access token used as refresh") null | 
 | [] | refresh_WithBlacklistedUser_ThrowsUnauthorizedException | void  |  | @Test @DisplayName("throws UnauthorizedException for blacklisted user") null | 
 | [] | refresh_WithDeletedUser_ThrowsUnauthorizedException | void  |  | @Test @DisplayName("throws UnauthorizedException for deleted user") null | 
 | [] | refresh_WithReusedToken_BlacklistsUserAndThrows | void  |  | @Test @DisplayName("detects token reuse and blacklists user") null | 
 | [] | refresh_ShouldMarkTokenAsUsed | void  |  | @Test @DisplayName("marks token as used in Redis") null | 

### AuthServiceApplicationTests

Annotations :🏷️  @SpringBootTest @Testcontainers(disabledWithoutDocker=true)


📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | static final | PostgreSQLContainer<?> | postgres | @Container  |  | 
  | static final | GenericContainer<?> | redis | @Container  |  | 
  | private | [UserRepository](#userrepository) | userRepository | @Autowired  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [static] | configureProperties | void  | DynamicPropertyRegistry registry | @DynamicPropertySource null | 
 | [] | contextLoads | void  |  | @Test null | 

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

🎮 CONTROLLER: com.orang.messageservice.controller.MessageController [/api/messages]
🏷️  @Slf4j @RestController @RequestMapping("/api/messages") @RequiredArgsConstructor @Validated

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→ /api/messages/{conversationId} | getChatHistory | ResponseEntity<Page<MessageResponse>>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId, @Valid [PageRequestDto](#pagerequestdto) pageRequest | null | 
 |   GET→ /api/messages/{conversationId}/search | searchMessages | ResponseEntity<Page<[MessageSearchResponse](#messagesearchresponse)>>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId, @RequestParam("q") String query, @Valid [PageRequestDto](#pagerequestdto) pageRequest | null | 
 |   GET→ /api/messages/{conversationId}/around/{messageId} | getMessagesAround | ResponseEntity<[MessagesAroundResponse](#messagesaroundresponse)>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId, @PathVariable UUID messageId, @RequestParam(defaultValue="50") int size | null | 
 |   POST→  | sendMessage | ResponseEntity<MessageResponse>  | @Valid @RequestBody [CreateMessageRequest](#createmessagerequest) request, @AuthenticationPrincipal String myUserId | null | 
 |   PUT→ /api/messages/{messageId} | editMessage | ResponseEntity<MessageResponse>  | @PathVariable UUID messageId, @Valid @RequestBody [EditMessageRequest](#editmessagerequest) request, @AuthenticationPrincipal String myUserId | null | 
 |   DELETE→ /api/messages/{messageId} | deleteMessage | ResponseEntity<Void>  | @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId | null | 
 |   GET→ /api/messages/mentions | getMyMentions | ResponseEntity<Page<MessageResponse>>  | @RequestParam(required=false) UUID conversationId, @RequestParam(defaultValue="0") int page, @RequestParam(defaultValue="20") int size, @AuthenticationPrincipal String myUserId | null | 

🎮 CONTROLLER: com.orang.messageservice.controller.PinnedMessageController [/api/conversations/{conversationId}/pins]
🏷️  @Slf4j @RestController @RequestMapping("/api/conversations/{conversationId}/pins") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/conversations/{conversationId}/pins/{messageId} | pinMessage | ResponseEntity<Void>  | @PathVariable UUID conversationId, @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId | null | 
 |   DELETE→ /api/conversations/{conversationId}/pins/{messageId} | unpinMessage | ResponseEntity<Void>  | @PathVariable UUID conversationId, @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId | null | 
 |   GET→  | getPinnedMessages | ResponseEntity<[PinnedMessagesResponse](#pinnedmessagesresponse)>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId | null | 
 |   GET→ /api/conversations/{conversationId}/pins/{messageId} | isPinned | ResponseEntity<Boolean>  | @PathVariable UUID conversationId, @PathVariable UUID messageId | null | 

🎮 CONTROLLER: com.orang.messageservice.controller.ReadReceiptController [/api/conversations/{conversationId}/read]
🏷️  @Slf4j @RestController @RequestMapping("/api/conversations/{conversationId}/read") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/conversations/{conversationId}/read/{messageId} | markAsRead | ResponseEntity<Void>  | @PathVariable UUID conversationId, @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId | null | 
 |   GET→ /api/conversations/{conversationId}/read/unread-count | getUnreadCount | ResponseEntity<Long>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId | null | 
 |   GET→  | getReadReceipt | ResponseEntity<[ReadReceiptResponse](#readreceiptresponse)>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId | null | 

🎮 CONTROLLER: com.orang.messageservice.controller.AttachmentController [/api/attachments]
🏷️  @RestController @RequestMapping("/api/attachments") @RequiredArgsConstructor @Slf4j

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/attachments/upload | uploadAttachment | ResponseEntity<[AttachmentResponse](#attachmentresponse)>  | @RequestParam("file") MultipartFile file, @RequestParam("conversationId") UUID conversationId, @AuthenticationPrincipal String myUserId | null | 
 |   GET→ /api/attachments/{attachmentId} | getAttachment | ResponseEntity<[AttachmentResponse](#attachmentresponse)>  | @PathVariable UUID attachmentId, @AuthenticationPrincipal String userIdStr | null | 
 |   GET→ /api/attachments/{attachmentId}/download | downloadAttachment | ResponseEntity<?>  | @PathVariable UUID attachmentId, @AuthenticationPrincipal String userId | null | 
 |   GET→ /api/attachments/{attachmentId}/thumbnail | downloadThumbnail | ResponseEntity<?>  | @PathVariable UUID attachmentId, @AuthenticationPrincipal String userId | null | 
 |   DELETE→ /api/attachments/{attachmentId} | deleteAttachment | ResponseEntity<Void>  | @PathVariable UUID attachmentId, @AuthenticationPrincipal String userIdStr | null | 

🔧 INTERNAL METHODS:
 | [private] | toResponse | [AttachmentResponse](#attachmentresponse)  | [Attachment](#attachment) attachment | null | 

🎮 CONTROLLER: com.orang.messageservice.controller.ConversationController [/api/conversations]
🏷️  @RestController @RequestMapping("/api/conversations") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→  | getConversations | ResponseEntity<List<ConversationResponse>>  | @AuthenticationPrincipal String userId | null | 
 |   POST→ /api/conversations/direct/{targetUserId} | getOrCreateDirectChat | ResponseEntity<ConversationResponse>  | @AuthenticationPrincipal String myUserId, @PathVariable UUID targetUserId | null | 
 |   POST→ /api/conversations/group | createGroupChat | ResponseEntity<ConversationResponse>  | @AuthenticationPrincipal String myUserId, @Valid @RequestBody [CreateGroupRequest](#creategrouprequest) request | null | 
 |   POST→ /api/conversations/{conversationId}/participants | addParticipants | ResponseEntity<ConversationResponse>  | @AuthenticationPrincipal String myUserId, @PathVariable UUID conversationId, @Valid @RequestBody [AddParticipantsRequest](#addparticipantsrequest) request | null | 
 |   DELETE→ /api/conversations/{conversationId}/participants/{userId} | removeParticipant | ResponseEntity<Void>  | @PathVariable UUID conversationId, @PathVariable UUID userId, @AuthenticationPrincipal String myUserId | null | 
 |   POST→ /api/conversations/{conversationId}/leave | leaveConversation | ResponseEntity<Void>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId | null | 
 |   PUT→ /api/conversations/{conversationId} | renameConversation | ResponseEntity<ConversationResponse>  | @PathVariable UUID conversationId, @RequestBody @Valid [RenameConversationRequest](#renameconversationrequest) request, @AuthenticationPrincipal String myUserId | null | 
 |   POST→ /api/conversations/{conversationId}/participants/{userId}/promote | promoteParticipant | ResponseEntity<ConversationResponse>  | @PathVariable UUID conversationId, @PathVariable UUID userId, @AuthenticationPrincipal String myUserId | null | 
 |   POST→ /api/conversations/{conversationId}/participants/{userId}/demote | demoteParticipant | ResponseEntity<ConversationResponse>  | @PathVariable UUID conversationId, @PathVariable UUID userId, @AuthenticationPrincipal String myUserId | null | 
 |   DELETE→ /api/conversations/{conversationId} | deleteConversation | ResponseEntity<Void>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId | null | 

🎮 CONTROLLER: com.orang.messageservice.controller.ReactionController [/api/messages/{messageId}/reactions]
🏷️  @Slf4j @RestController @RequestMapping("/api/messages/{messageId}/reactions") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/messages/{messageId}/reactions/{reactionType} | toggleReaction | ResponseEntity<Map<ReactionType,Long>>  | @PathVariable UUID messageId, @PathVariable [ReactionType](#reactiontype) reactionType, @AuthenticationPrincipal String myUserId | null | 
 |   GET→  | getReactions | ResponseEntity<Map<ReactionType,Long>>  | @PathVariable UUID messageId | null | 
 |   GET→ /api/messages/{messageId}/reactions/mine | getMyReaction | ResponseEntity<Optional<[ReactionType](#reactiontype)>>  | @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId | null | 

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

### UserServiceApplication

Annotations :🏷️  @SpringBootApplication @ComponentScan(basePackages={ "com.orang.userservice", "com.orang.shared.exception" })


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args | null | 

🎮 CONTROLLER: com.orang.userservice.controller.ProfileController [/api/users]
🏷️  @RestController @RequestMapping("/api/users") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→ /api/users/{userId}/profile | getProfile | ResponseEntity<[ProfileResponse](#profileresponse)>  | @PathVariable UUID userId | null | 
 |   POST→ /api/users/{userId}/profile | createProfile | ResponseEntity<[ProfileResponse](#profileresponse)>  | @PathVariable UUID userId, @RequestParam String displayName | null | 
 |   PUT→ /api/users/{userId}/profile | updateProfile | ResponseEntity<[ProfileResponse](#profileresponse)>  | @PathVariable UUID userId, @Valid @RequestBody [UpdateProfileRequest](#updateprofilerequest) profile | null | 
 |   GET→ /api/users/search | searchProfiles | ResponseEntity<List<[ProfileResponse](#profileresponse)>>  | @RequestParam String query | null | 
 |   POST→ /api/users/batch | getProfilesByIds | ResponseEntity<Map<UUID,UserSummaryDto>>  | @Valid @RequestBody [BatchUserRequest](#batchuserrequest) request | null | 

🎮 CONTROLLER: com.orang.userservice.controller.PresenceController [/api/users]
🏷️  @RestController @RequestMapping("/api/users") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→ /api/users/{userId}/status | getUserStatus | ResponseEntity<[UserStatusResponse](#userstatusresponse)>  | @PathVariable String userId | null | 
 |   POST→ /api/users/status/batch | getBatchStatus | ResponseEntity<List<[UserStatusResponse](#userstatusresponse)>>  | @Valid @RequestBody [BatchStatusRequest](#batchstatusrequest) request | null | 
 |   GET→ /api/users/{userId}/last-seen | getLastSeen | ResponseEntity<[LastSeenResponse](#lastseenresponse)>  | @PathVariable String userId | null | 
 |   GET→ /api/users/{userId}/sessions | getUserSessions | ResponseEntity<List<[SessionInfoResponse](#sessioninforesponse)>>  | @PathVariable String userId | null | 
 |   DELETE→ /api/users/{userId}/sessions/{sessionId} | terminateSession | ResponseEntity<Void>  | @PathVariable String userId, @PathVariable String sessionId, @AuthenticationPrincipal String authenticatedUserId | null | 

🎮 CONTROLLER: com.orang.userservice.controller.ContactController [/api/contacts]
🏷️  @RestController @RequestMapping("/api/contacts") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/contacts/request/{targetUserId} | sendRequest | ResponseEntity<[ContactResponse](#contactresponse)>  | @AuthenticationPrincipal String userId, @PathVariable UUID targetUserId | restriction: requester and requestee must be different users | 
 |   POST→ /api/contacts/block/{targetUserId} | blockUser | ResponseEntity<[ContactResponse](#contactresponse)>  | @AuthenticationPrincipal String userId, @PathVariable UUID targetUserId | null | 
 |   DELETE→ /api/contacts/block/{targetUserId} | unblockUser | ResponseEntity<Void>  | @AuthenticationPrincipal String userId, @PathVariable UUID targetUserId | null | 
 |   POST→ /api/contacts/{contactId}/accept | acceptRequest | ResponseEntity<[ContactResponse](#contactresponse)>  | @AuthenticationPrincipal String userId, @PathVariable UUID contactId | null | 
 |   POST→ /api/contacts/{contactId}/reject | rejectRequest | ResponseEntity<Void>  | @AuthenticationPrincipal String userId, @PathVariable UUID contactId | null | 
 |   POST→ /api/contacts/{contactId}/cancel | cancelRequest | ResponseEntity<Void>  | @AuthenticationPrincipal String userId, @PathVariable UUID contactId | null | 
 |   DELETE→ /api/contacts/{contactId} | removeContact | ResponseEntity<Void>  | @AuthenticationPrincipal String userId, @PathVariable UUID contactId | null | 
 |   GET→  | getContacts | ResponseEntity<List<[ContactResponse](#contactresponse)>>  | @AuthenticationPrincipal String userId | null | 
 |   GET→ /api/contacts/pending/incoming | getIncomingRequests | ResponseEntity<List<[ContactResponse](#contactresponse)>>  | @AuthenticationPrincipal String userId | null | 
 |   GET→ /api/contacts/pending/outgoing | getOutgoingRequests | ResponseEntity<List<[ContactResponse](#contactresponse)>>  | @AuthenticationPrincipal String userId | null | 
 |   GET→ /api/contacts/blocked | getBlockedUsers | ResponseEntity<List<[ContactResponse](#contactresponse)>>  | @AuthenticationPrincipal String userId | null | 

🔧 INTERNAL METHODS:
 | [private] | toContactResponse | [ContactResponse](#contactresponse)  | [Contact](#contact) contact | null | 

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

### ApiGatewayApplication

Annotations :🏷️  @SpringBootApplication


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args | null | 

### RateLimitingConfig

Annotations :🏷️  @Configuration


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | jwtUtils | [JwtUtils](shared-library#jwtutils)  | @Value("${jwt.secret}") String secretKey | @Bean null | 
 | [public] | ipKeyResolver | KeyResolver  |  | @Bean @Primary null | 
 | [public] | userKeyResolver | KeyResolver  | [JwtUtils](shared-library#jwtutils) jwtUtils | @Bean null | 

### ApiGatewayApplicationTests

Annotations :🏷️  @SpringBootTest


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | contextLoads | void  |  | @Test null | 
