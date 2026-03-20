# chat-service Documentation

Generated on: Fri Mar 20 19:32:31 CET 2026
[test](#messagetype)
- [Enums](#enums)
## Table of Contents

- [REST Controllers](#rest-controllers)
- [Supporting Classes](#supporting-classes)

## REST Controllers

### ChatController

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| null | `/chat.send` | AAAAAAAAAAAAAAAAAAAAAAAA | "/chat.send" | void |

## Supporting Classes

### ChatServiceApplication

**Type:** Regular Class

Package: `com.orang.chatservice`

#### Methods

| Method | Return Type | Modifiers | Description |
|--------|-------------|-----------|-------------|
| `main()` | void | public static |  |

### ChatMessage

**Type:** Regular Class

Package: `com.orang.chatservice.dto`

## Fields

| Field | Type | Modifiers | Description |
|-------|------|-----------|-------------|
 | UUID|  | private |  |
 | UUID|  | private |  |
 | String|  | private |  |
 | LocalDateTime|  | private |  |
 |[MessageType](chat-service#messagetype)|  | private |  |

### JwtService

**Type:** Regular Class

Package: `com.orang.chatservice.service`

## Fields

| Field | Type | Modifiers | Description |
|-------|------|-----------|-------------|
 | SecretKey|  | private final |  |

#### Methods

| Method | Return Type | Modifiers | Description |
|--------|-------------|-----------|-------------|
| `validateToken()` | Claims | public |  |
| `extractUserId()` | UUID | public |  |
| `isTokenValid()` | boolean | public |  |
| `null()` | void |  |  |

### WebSocketSecurityConfig

**Type:** Regular Class

Package: `com.orang.chatservice.config`

## Fields

| Field | Type | Modifiers | Description |
|-------|------|-----------|-------------|
 |[JwtService](auth-service#jwtservice)|  | private final |  |

#### Methods

| Method | Return Type | Modifiers | Description |
|--------|-------------|-----------|-------------|
| `configureClientInboundChannel()` | void | public |  |
| `ChannelInterceptor()` | void |  |  |
| `null()` | void |  |  |
| `null()` | void |  |  |

### WebSocketConfig

**Type:** Regular Class

Package: `com.orang.chatservice.config`

## Fields

| Field | Type | Modifiers | Description |
|-------|------|-----------|-------------|
 | String|  | private |  |
 | String|  | private |  |
 | String|  | private |  |

#### Methods

| Method | Return Type | Modifiers | Description |
|--------|-------------|-----------|-------------|
| `registerStompEndpoints()` | void | public |  |
| `configureMessageBroker()` | void | public |  |

### SecurityConfig

**Type:** Regular Class

Package: `com.orang.chatservice.config`

#### Methods

| Method | Return Type | Modifiers | Description |
|--------|-------------|-----------|-------------|
| `securityFilterChain()` | SecurityFilterChain | public |  |

### WebSocketEventListener

**Type:** Regular Class

Package: `com.orang.chatservice.event`

## Fields

| Field | Type | Modifiers | Description |
|-------|------|-----------|-------------|
 | RedisTemplate<String,| String> | private final |  |

#### Methods

| Method | Return Type | Modifiers | Description |
|--------|-------------|-----------|-------------|
| `handleWebSocketConnectListener()` | void | public |  |
| `null()` | void |  |  |
| `handleWebSocketDisconnectListener()` | void | public |  |
| `null()` | void |  |  |

## Supporting Enums

### MessageType

**Type:** Enum

Package: `com.orang.chatservice.dto`

#### Enum Constants

| Constant | Description | Parameters | Annotations |
|----------|-------------|------------|-------------|
| `CHAT` |  | none | none |
| `JOIN` |  | none | none |
| `LEAVE` |  | none | none |
| `TYPING` |  | none | none |

