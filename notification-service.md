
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
