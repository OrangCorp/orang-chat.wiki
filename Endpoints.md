# Endpoints Documentation

Generated on: Mon Mar 23 13:36:53 CET 2026

## Table of Contents

- [Endpoints](#endpoints)

## Endpoints

### AuthController

**Base Path:** `/api/auth`

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| register | `/register` |  | none | ResponseEntity<AuthResponse> |
| login | `/login` |  | none | ResponseEntity<AuthResponse> |

### GlobalExceptionHandler

*No endpoints documented*


### ChatController

> Endpoints for the chat system

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| processMessage | `/chat.send` |  | [ChatMessage](#ChatMessage) message | void |

### ProfileController

**Base Path:** `/api/users`

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| createProfile | `/{userId}/profile` |  | UUID userId String displayName | ResponseEntity<ProfileResponse> |
| setOnlineStatus | `/{userId}/online` |  | UUID userId = "true" | ResponseEntity<Void> |
| getProfile | `/{userId}/profile` |  | UUID userId | ResponseEntity<ProfileResponse> |
| searchProfiles | `/search` |  | String query | ResponseEntity<List<ProfileResponse>> |
| updateProfile | `/{userId}/profile` |  | UUID userId [UpdateProfileRequest](#UpdateProfileRequest) profile | ResponseEntity<ProfileResponse> |

### ContactController

**Base Path:** `/api/users`

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| addContact | `/{userId}/contacts/{contactUserId}` |  | UUID userId UUID contactUserId | ResponseEntity<ContactResponse> |
| getContacts | `/{userId}/contacts` |  | UUID userId | ResponseEntity<List<ContactResponse>> |
| removeContact | `/{userId}/contacts/{contactUserId}` |  | UUID userId UUID contactUserId | ResponseEntity<Void> |

### MessageController

**Base Path:** `/api/messages`

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| getChatHistory | `/{conversationId}` |  | UUID conversationId String myUserId = "0" | ResponseEntity<Page<MessageResponse>> |

### ConversationController

**Base Path:** `/api/conversations`

| Method | Path | Description | Parameters | Returns |
|--------|------|-------------|------------|--------|
| getOrCreateDirectChat | `/direct/{targetUserId}` |  | String myUserId UUID targetUserId | ResponseEntity<ConversationResponse> |
| createGroupChat | `/group` |  | String myUserId [CreateGroupRequest](#CreateGroupRequest) request | ResponseEntity<ConversationResponse> |
| getConversations | `/` |  | String userId | ResponseEntity<List<ConversationResponse>> |


