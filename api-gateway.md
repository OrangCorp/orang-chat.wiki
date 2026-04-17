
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
