
### ChatServiceApplication

🏷️  @SpringBootApplication @ComponentScan(basePackages={ "com.orang.chatservice", "com.orang.shared.exception" })

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args |  | 

### MessageEventListener

🏷️  @Slf4j @Component @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | SimpMessagingTemplate | messagingTemplate |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | handleMessageEdited | void  | [MessageEditedEvent](shared-library#messageeditedevent) event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "message.edited.queue", durable = "true"), exchange = @Exchange(value = "chat.exchange", type = "topic"), key = "message.edited"))  | 
 | [public] | handleMessageDeleted | void  | [MessageDeletedEvent](shared-library#messagedeletedevent) event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "message.deleted.queue", durable = "true"), exchange = @Exchange(value = "chat.exchange", type = "topic"), key = "message.deleted"))  | 
 | [public] | handleMessageReaction | void  | MessageReactionEvent event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "message.reaction.queue", durable = "true"), exchange = @Exchange(value = "chat.exchange", type = "topic"), key = "message.reaction"))  | 
 | [public] | handleMessagePin | void  | MessagePinnedEvent event | @RabbitListener(bindings=@QueueBinding(value = @Queue(value = "message.pin.queue", durable = "true"), exchange = @Exchange(value = "chat.exchange", type = "topic"), key = "message.pin"))  | 

### WebSocketEventListener

🏷️  @Component @Slf4j @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [PresenceService](#presenceservice) | presenceService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | handleWebSocketConnectListener | void  | SessionConnectedEvent event | @EventListener  | 
 | [public] | handleWebSocketDisconnectListener | void  | SessionDisconnectEvent event | @EventListener  | 

### GroupEventListener

🏷️  @Slf4j @Component @RequiredArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | SimpMessagingTemplate | messagingTemplate |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | handleGroupEvent | void  | [GroupEvent](shared-library#groupevent) event | @RabbitListener(queues="chat.group.events")  | 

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

### PresenceService

🏷️  @Service @Slf4j

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | RedisTemplate<String,String> | redisTemplate |  |  | 
  | private final | [PresenceUtils](shared-library#presenceutils) | presenceUtils |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | PresenceService |  | RedisTemplate<String,String> redisTemplate |  | 
 | [public] | addSession | void  | String userId, String sessionId, Map<String,String> metadata |  | 
 | [public] | removeSession | void  | String userId, String sessionId |  | 
 | [public] | updateLastActivity | void  | String userId |  | 
 | [public] | refreshSession | void  | String userId, String sessionId |  | 
 | [public] | terminateSession | boolean  | String sessionId |  | 
 | [public] | getUserStatus | [UserStatus](shared-library#userstatus)  | String userId |  | 
 | [public] | isUserOnline | boolean  | String userId |  | 
 | [public] | getLastActivityTime | Long  | String userId |  | 
 | [public] | getActiveSessions | Set<String>  | String userId |  | 
 | [public] | getSessionCount | int  | String userId |  | 
 | [public] | getSessionMetadata | Map<Object,Object>  | String sessionId |  | 
 | [public] | getBatchUserStatus | Map<String,[UserStatus](shared-library#userstatus)>  | List<String> userIds |  | 

### RabbitMQConfig

🏷️  @Configuration

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | jsonMessageConverter | MessageConverter  |  | @Bean  | 
 | [public] | groupExchange | TopicExchange  |  | @Bean  | 
 | [public] | groupEventsQueue | Queue  |  | @Bean  | 
 | [public] | groupEventsBinding | Binding  | TopicExchange groupExchange, Queue groupEventsQueue | @Bean  | 

### WebSocketSecurityConfig

🏷️  @Configuration @RequiredArgsConstructor @Order(Ordered.HIGHEST_PRECEDENCE + 99)

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [JwtService](#jwtservice) | jwtService |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | configureClientInboundChannel | void  | ChannelRegistration registration | @Override  | 
 | [public] | preSend | [Message](message-service#message)<?>  | @NonNull [Message](message-service#message)<?> message, @NonNull MessageChannel channel | @Override  | 

### WebSocketConfig

🏷️  @Configuration @EnableWebSocketMessageBroker

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | rabbitHost | @Value("${spring.rabbitmq.host}")  |  | 
  | private | String | rabbitUser | @Value("${spring.rabbitmq.username}")  |  | 
  | private | String | rabbitPassword | @Value("${spring.rabbitmq.password}")  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | registerStompEndpoints | void  | StompEndpointRegistry registry | @Override  | 
 | [public] | configureMessageBroker | void  | MessageBrokerRegistry registry |  | 

### SecurityConfig

🏷️  @Configuration @EnableWebSecurity

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | securityFilterChain | SecurityFilterChain  | HttpSecurity http | @Bean  | 
