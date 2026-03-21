# Controllers Documentation

Generated on: Sat Mar 21 17:19:25 CET 2026



### AuthController

**Base Path:** `/api/auth`

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| register | `/register` |  | "/register" | void |
| login | `/login` |  | "/login" | void |

### GlobalExceptionHandler

*No endpoints documented*


### ChatController

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| processMessage | `/chat.send` | AAAAAAAAAAAAAAAAAAAAAAAA | "/chat.send" | void |

### ProfileController

**Base Path:** `/api/users`

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| createProfile | `/{userId}/profile` |  | "/{userId}/profile" | void |
| setOnlineStatus | `/{userId}/online` |  | "/{userId}/online" | void |
| getProfile | `/{userId}/profile` |  | "/{userId}/profile" | void |
| searchProfiles | `/search` |  | "/search" | void |
| updateProfile | `/{userId}/profile` |  | "/{userId}/profile" | void |

### ContactController

**Base Path:** `/api/users`

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| addContact | `/{userId}/contacts/{contactUserId}` |  | "/{userId}/contacts/{contactUserId}" | void |
| getContacts | `/{userId}/contacts` |  | "/{userId}/contacts" | void |
| removeContact | `/{userId}/contacts/{contactUserId}` |  | "/{userId}/contacts/{contactUserId}" | void |

### MessageController

**Base Path:** `/api/messages`

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| getChatHistory | `/{conversationId}` |  | "/{conversationId}" | void |

### ConversationController

**Base Path:** `/api/conversations`

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| getOrCreateDirectChat | `/direct/{targetUserId}` |  | "/direct/{targetUserId}" | void |
| getConversations | `/` |  | String userId | void |

