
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
