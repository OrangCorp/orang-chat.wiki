
### ChatServiceApplication

Annotations :🏷️  @SpringBootApplication @ComponentScan(basePackages={ "com.orang.chatservice", "com.orang.shared.exception" })


🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args | null | 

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
