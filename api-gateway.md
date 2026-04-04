
### ApiGatewayApplication

🏷️  @SpringBootApplication

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public, static] | main | void  | String[] args |  | 

### RateLimitingConfig

🏷️  @Configuration

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [public] | jwtUtils | [JwtUtils](shared-library#jwtutils)  | @Value("${jwt.secret}") String secretKey | @Bean  | 
 | [public] | ipKeyResolver | KeyResolver  |  | @Bean @Primary  | 
 | [public] | userKeyResolver | KeyResolver  | [JwtUtils](shared-library#jwtutils) jwtUtils | @Bean  | 

### ApiGatewayApplicationTests

🏷️  @SpringBootTest

🔧 METHODS:
|Modifiers | Name| Return Type | Arguments| Annotations|Comments |
|------|-------|------|-------------|-----|--------|
 | [] | contextLoads | void  |  | @Test  | 
