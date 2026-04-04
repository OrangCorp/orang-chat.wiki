
### AuthServiceApplication

🏷️  @SpringBootApplication @ComponentScan(basePackages={ "com.orang.authservice", "com.orang.shared.exception" })

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args |  | 

### RegisterRequest

🏷️  @Data

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | email | @NotBlank(message="Email is required") @Email(message="Invalid email format") @Size(min=5, max=100, message="Email must be between 5 and 100 characters long")  |  | 
  | private | String | password | @NotBlank(message="Password is required") @Size(min=8, message="Password must be at least 8 characters long")  |  | 
  | private | String | displayName | @NotBlank(message="Display name is required") @Size(min=2, max=50, message="Display name must be between 2 and 50 characters")  |  | 

### RefreshRequest

🏷️  @Data @AllArgsConstructor @NoArgsConstructor

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | String | refreshToken | @NotBlank(message="Refresh token is required")  |  | 

### AuthResponse

🏷️  @Data @AllArgsConstructor @NoArgsConstructor @Builder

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

### LoginRequest

🏷️  @Data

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
  |    createdAt               | LocalDateTime   | READONLY, GENERATED            | 
  |    updatedAt               | LocalDateTime   | READONLY, GENERATED            | 

### UserRepository

🏷️  @Repository

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | findByEmail | Optional<[User](#user)>  | String email |  | 
 | [] | existsByEmail | boolean  | String email |  | 

### JwtService

🏷️  @Service

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | SecretKey | secretKey |  |  | 
  | private final | long | expiration |  |  | 
  | private final | long | refreshExpiration |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | JwtService |  | @Value("${jwt.secret}") String secretKey, @Value("${jwt.expiration}") long expiration, @Value("${jwt.refresh-expiration}") long refreshExpiration |  | 
 | [public] | generateToken | String  | UUID userId, String email |  | 
 | [public] | generateRefreshToken | String  | UUID userId |  | 
 | [public] | validateToken | Claims  | String token |  | 
 | [public] | extractUserId | UUID  | String token |  | 
 | [public] | extractEmail | String  | String token |  | 
 | [public] | extractTokenId | String  | String token |  | 
 | [public] | isRefreshToken | boolean  | String token |  | 
 | [public] | isAccessToken | boolean  | String token |  | 

### AuthService

🏷️  @Service @RequiredArgsConstructor @Slf4j

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private final | [UserRepository](#userrepository) | userRepository |  |  | 
  | private final | PasswordEncoder | passwordEncoder |  |  | 
  | private final | [JwtService](chat-service#jwtservice) | jwtService |  |  | 
  | private final | RabbitTemplate | rabbitTemplate |  |  | 
  | private final | RedisTemplate<String,String> | redisTemplate |  |  | 
  | private | long | jwtExpiration | @Value("${jwt.expiration}")  |  | 
  | private | long | refreshExpiration | @Value("${jwt.refresh-expiration}")  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | register | [AuthResponse](#authresponse)  | [RegisterRequest](#registerrequest) registerRequest | @Transactional  | 
 | [public] | login | [AuthResponse](#authresponse)  | [LoginRequest](#loginrequest) loginRequest |  | 
 | [public] | refreshToken | [AuthResponse](#authresponse)  | [RefreshRequest](#refreshrequest) request |  | 
 | [private] | publishUserRegisteredEventAfterCommit | void  | [UserRegisteredEvent](shared-library#userregisteredevent) userEvent |  | 
 | [public] | afterCommit | void  |  | @Override  | 
 | [private] | buildAuthResponse | [AuthResponse](#authresponse)  | [User](#user) user, String accessToken, String refreshToken |  | 
 | [private] | isUserBlacklisted | boolean  | UUID userId |  | 
 | [private] | markTokenAsUsed | boolean  | String tokenId, UUID userId, long ttlSeconds |  | 
 | [private] | isTokenAlreadyUsed | boolean  | String tokenId |  | 
 | [public] | blacklistUser | void  | UUID userId, long ttlSeconds |  | 
 | [public] | removeUserFromBlacklist | void  | UUID userId |  | 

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
 | [public] | authServiceOpenAPI | OpenAPI  |  | @Bean  | 

### SecurityConfig

🏷️  @Configuration @EnableWebSecurity

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | passwordEncoder | PasswordEncoder  |  | @Bean  | 
 | [public] | securityFilterChain | SecurityFilterChain  | HttpSecurity http | @Bean  | 

### RedisConfig

🏷️  @Configuration

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | redisTemplate | RedisTemplate<String,String>  | RedisConnectionFactory connectionFactory | @Bean  | 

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
 | [] | setUp | void  |  | @BeforeEach  | 
 | [] | shouldGenerateValidAccessToken | void  |  | @Test  | 
 | [] | shouldGenerateValidRefreshToken | void  |  | @Test  | 
 | [] | shouldExtractUserIdCorrectly | void  |  | @Test  | 
 | [] | shouldIdentifyAccessTokenCorrectly | void  |  | @Test  | 
 | [] | shouldIdentifyRefreshTokenCorrectly | void  |  | @Test  | 
 | [] | shouldRejectInvalidTokens | void  |  | @Test  | 
 | [] | shouldRejectExpiredTokens | void  |  | @Test  | 
 | [] | shouldGenerateRefreshTokenWithJti | void  |  | @Test  | 
 | [] | shouldGenerateUniqueJtiForEachToken | void  |  | @Test  | 

### RefreshTests

🏷️  @ExtendWith(MockitoExtension.class) @MockitoSettings(strictness=LENIENT) @Nested @DisplayName("Login Tests") @Nested @DisplayName("Refresh Token Tests")

📋 FIELDS:
|Modifiers | Type | Name | Annotations | Comments |
|------|-------|------|-------------|-------------|
  | private | [UserRepository](#userrepository) | userRepository | @Mock  |  | 
  | private | PasswordEncoder | passwordEncoder | @Mock  |  | 
  | private | RabbitTemplate | rabbitTemplate | @Mock  |  | 
  | private | [JwtService](chat-service#jwtservice) | jwtService | @Mock  |  | 
  | private | RedisTemplate<String,String> | redisTemplate | @Mock  |  | 
  | private | ValueOperations<String,String> | valueOperations | @Mock  |  | 
  | private | [AuthService](#authservice) | authService | @InjectMocks  |  | 
  | private | [User](#user) | testUser |  |  | 
  | private | [LoginRequest](#loginrequest) | loginRequest |  |  | 
  | private | [RefreshRequest](#refreshrequest) | refreshRequest |  |  | 
  | private final | String | validRefreshToken |  |  | 
  | private final | String | tokenId |  |  | 

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | setUp | void  |  | @BeforeEach  | 
 | [] | setUp | void  |  | @BeforeEach  | 
 | [] | login_WithValidCredentials_ReturnsAuthResponse | void  |  | @Test @DisplayName("returns auth response with both tokens for valid credentials")  | 
 | [] | login_WithNonExistentEmail_ThrowsUnauthorizedException | void  |  | @Test @DisplayName("throws UnauthorizedException for non-existent email")  | 
 | [] | login_WithWrongPassword_ThrowsUnauthorizedException | void  |  | @Test @DisplayName("throws UnauthorizedException for wrong password")  | 
 | [] | setUp | void  |  | @BeforeEach  | 
 | [] | refresh_WithValidRefreshToken_ReturnsNewTokens | void  |  | @Test @DisplayName("returns new tokens for valid refresh token")  | 
 | [] | refresh_WithInvalidToken_ThrowsUnauthorizedException | void  |  | @Test @DisplayName("throws UnauthorizedException for invalid token")  | 
 | [] | refresh_WithAccessToken_ThrowsUnauthorizedException | void  |  | @Test @DisplayName("throws UnauthorizedException when access token used as refresh")  | 
 | [] | refresh_WithBlacklistedUser_ThrowsUnauthorizedException | void  |  | @Test @DisplayName("throws UnauthorizedException for blacklisted user")  | 
 | [] | refresh_WithDeletedUser_ThrowsUnauthorizedException | void  |  | @Test @DisplayName("throws UnauthorizedException for deleted user")  | 
 | [] | refresh_WithReusedToken_BlacklistsUserAndThrows | void  |  | @Test @DisplayName("detects token reuse and blacklists user")  | 
 | [] | refresh_ShouldMarkTokenAsUsed | void  |  | @Test @DisplayName("marks token as used in Redis")  | 

### AuthServiceApplicationTests

🏷️  @SpringBootTest @Disabled("Requires database - we'll enable this later with Testcontainers")

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | contextLoads | void  |  | @Test  | 
