
🎮 CONTROLLER: com.orang.chatservice.controller.PresenceController
🏷️  @Controller @RequiredArgsConstructor @Slf4j

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   WS→ /presence.heartbeat | handleHeartbeat | void  | Principal userPrincipal, StompHeaderAccessor accessor |  | 

🎮 CONTROLLER: com.orang.chatservice.controller.ChatController
🏷️  @Slf4j @Controller @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   WS→ /chat.send | processMessage | void  | @Payload [ChatMessagePayload](shared-library#chatmessagepayload) message |  | 

🎮 CONTROLLER: com.orang.authservice.controller.AuthController [/api/auth]
🏷️  @RestController @RequestMapping("/api/auth") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/auth/register | register | ResponseEntity<[AuthResponse](auth-service#authresponse)>  | @Valid @RequestBody [RegisterRequest](auth-service#registerrequest) request |  | 
 |   POST→ /api/auth/login | login | ResponseEntity<[AuthResponse](auth-service#authresponse)>  | @Valid @RequestBody [LoginRequest](auth-service#loginrequest) request |  | 
 |   POST→ /api/auth/logout | logout | ResponseEntity<Void>  | @RequestHeader("Authorization") String authHeader |  | 
 |   POST→ /api/auth/refresh | refreshToken | ResponseEntity<[AuthResponse](auth-service#authresponse)>  | @Valid @RequestBody [RefreshRequest](auth-service#refreshrequest) refreshToken |  | 

🎮 CONTROLLER: com.orang.messageservice.controller.MessageController [/api/messages]
🏷️  @Slf4j @RestController @RequestMapping("/api/messages") @RequiredArgsConstructor @Validated

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→ /api/messages/{conversationId} | getChatHistory | ResponseEntity<Page<[MessageResponse](message-service#messageresponse)>>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId, @Valid [PageRequestDto](message-service#pagerequestdto) pageRequest |  | 
 |   GET→ /api/messages/{conversationId}/search | searchMessages | ResponseEntity<Page<[MessageSearchResponse](message-service#messagesearchresponse)>>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId, @RequestParam("q") String query, @Valid [PageRequestDto](message-service#pagerequestdto) pageRequest |  | 
 |   GET→ /api/messages/{conversationId}/around/{messageId} | getMessagesAround | ResponseEntity<[MessagesAroundResponse](message-service#messagesaroundresponse)>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId, @PathVariable UUID messageId, @RequestParam(defaultValue="50") int size |  | 
 |   PUT→ /api/messages/{messageId} | editMessage | ResponseEntity<[MessageResponse](message-service#messageresponse)>  | @PathVariable UUID messageId, @Valid @RequestBody [EditMessageRequest](message-service#editmessagerequest) request, @AuthenticationPrincipal String myUserId |  | 
 |   DELETE→ /api/messages/{messageId} | deleteMessage | ResponseEntity<Void>  | @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId |  | 

🎮 CONTROLLER: com.orang.messageservice.controller.PinnedMessageController [/api/conversations/{conversationId}/pins]
🏷️  @Slf4j @RestController @RequestMapping("/api/conversations/{conversationId}/pins") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/conversations/{conversationId}/pins/{messageId} | pinMessage | ResponseEntity<Void>  | @PathVariable UUID conversationId, @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId |  | 
 |   DELETE→ /api/conversations/{conversationId}/pins/{messageId} | unpinMessage | ResponseEntity<Void>  | @PathVariable UUID conversationId, @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId |  | 
 |   GET→  | getPinnedMessages | ResponseEntity<[PinnedMessagesResponse](message-service#pinnedmessagesresponse)>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId |  | 
 |   GET→ /api/conversations/{conversationId}/pins/{messageId} | isPinned | ResponseEntity<Boolean>  | @PathVariable UUID conversationId, @PathVariable UUID messageId |  | 

🎮 CONTROLLER: com.orang.messageservice.controller.ReadReceiptController [/api/conversations/{conversationId}/read]
🏷️  @Slf4j @RestController @RequestMapping("/api/conversations/{conversationId}/read") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/conversations/{conversationId}/read/{messageId} | markAsRead | ResponseEntity<Void>  | @PathVariable UUID conversationId, @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId |  | 
 |   GET→ /api/conversations/{conversationId}/read/unread-count | getUnreadCount | ResponseEntity<Long>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId |  | 
 |   GET→  | getReadReceipt | ResponseEntity<[ReadReceiptResponse](message-service#readreceiptresponse)>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId |  | 

🎮 CONTROLLER: com.orang.messageservice.controller.ConversationController [/api/conversations]
🏷️  @RestController @RequestMapping("/api/conversations") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→  | getConversations | ResponseEntity<List<ConversationResponse>>  | @AuthenticationPrincipal String userId |  | 
 |   POST→ /api/conversations/direct/{targetUserId} | getOrCreateDirectChat | ResponseEntity<ConversationResponse>  | @AuthenticationPrincipal String myUserId, @PathVariable UUID targetUserId |  | 
 |   POST→ /api/conversations/group | createGroupChat | ResponseEntity<ConversationResponse>  | @AuthenticationPrincipal String myUserId, @Valid @RequestBody [CreateGroupRequest](message-service#creategrouprequest) request |  | 
 |   POST→ /api/conversations/{conversationId}/participants | addParticipants | ResponseEntity<ConversationResponse>  | @AuthenticationPrincipal String myUserId, @PathVariable UUID conversationId, @Valid @RequestBody [AddParticipantsRequest](message-service#addparticipantsrequest) request |  | 
 |   DELETE→ /api/conversations/{conversationId}/participants/{userId} | removeParticipant | ResponseEntity<Void>  | @PathVariable UUID conversationId, @PathVariable UUID userId, @AuthenticationPrincipal String myUserId |  | 
 |   POST→ /api/conversations/{conversationId}/leave | leaveConversation | ResponseEntity<Void>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId |  | 
 |   PUT→ /api/conversations/{conversationId} | renameConversation | ResponseEntity<ConversationResponse>  | @PathVariable UUID conversationId, @RequestBody @Valid [RenameConversationRequest](message-service#renameconversationrequest) request, @AuthenticationPrincipal String myUserId |  | 
 |   POST→ /api/conversations/{conversationId}/participants/{userId}/promote | promoteParticipant | ResponseEntity<ConversationResponse>  | @PathVariable UUID conversationId, @PathVariable UUID userId, @AuthenticationPrincipal String myUserId |  | 
 |   POST→ /api/conversations/{conversationId}/participants/{userId}/demote | demoteParticipant | ResponseEntity<ConversationResponse>  | @PathVariable UUID conversationId, @PathVariable UUID userId, @AuthenticationPrincipal String myUserId |  | 
 |   DELETE→ /api/conversations/{conversationId} | deleteConversation | ResponseEntity<Void>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId |  | 

🎮 CONTROLLER: com.orang.messageservice.controller.ReactionController [/api/messages/{messageId}/reactions]
🏷️  @Slf4j @RestController @RequestMapping("/api/messages/{messageId}/reactions") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/messages/{messageId}/reactions/{reactionType} | toggleReaction | ResponseEntity<Map<ReactionType,Long>>  | @PathVariable UUID messageId, @PathVariable [ReactionType](message-service#reactiontype) reactionType, @AuthenticationPrincipal String myUserId |  | 
 |   GET→  | getReactions | ResponseEntity<Map<ReactionType,Long>>  | @PathVariable UUID messageId |  | 
 |   GET→ /api/messages/{messageId}/reactions/mine | getMyReaction | ResponseEntity<Optional<[ReactionType](message-service#reactiontype)>>  | @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId |  | 

🎮 CONTROLLER: com.orang.userservice.controller.ProfileController [/api/users]
🏷️  @RestController @RequestMapping("/api/users") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→ /api/users/{userId}/profile | getProfile | ResponseEntity<[ProfileResponse](user-service#profileresponse)>  | @PathVariable UUID userId |  | 
 |   POST→ /api/users/{userId}/profile | createProfile | ResponseEntity<[ProfileResponse](user-service#profileresponse)>  | @PathVariable UUID userId, @RequestParam String displayName |  | 
 |   PUT→ /api/users/{userId}/profile | updateProfile | ResponseEntity<[ProfileResponse](user-service#profileresponse)>  | @PathVariable UUID userId, @Valid @RequestBody [UpdateProfileRequest](user-service#updateprofilerequest) profile |  | 
 |   GET→ /api/users/search | searchProfiles | ResponseEntity<List<[ProfileResponse](user-service#profileresponse)>>  | @RequestParam String query |  | 
 |   POST→ /api/users/batch | getProfilesByIds | ResponseEntity<Map<UUID,UserSummaryDto>>  | @Valid @RequestBody [BatchUserRequest](user-service#batchuserrequest) request |  | 

🎮 CONTROLLER: com.orang.userservice.controller.PresenceController [/api/users]
🏷️  @RestController @RequestMapping("/api/users") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→ /api/users/{userId}/status | getUserStatus | ResponseEntity<[UserStatusResponse](user-service#userstatusresponse)>  | @PathVariable String userId |  | 
 |   POST→ /api/users/status/batch | getBatchStatus | ResponseEntity<List<[UserStatusResponse](user-service#userstatusresponse)>>  | @Valid @RequestBody [BatchStatusRequest](user-service#batchstatusrequest) request |  | 
 |   GET→ /api/users/{userId}/last-seen | getLastSeen | ResponseEntity<[LastSeenResponse](user-service#lastseenresponse)>  | @PathVariable String userId |  | 
 |   GET→ /api/users/{userId}/sessions | getUserSessions | ResponseEntity<List<[SessionInfoResponse](user-service#sessioninforesponse)>>  | @PathVariable String userId |  | 
 |   DELETE→ /api/users/{userId}/sessions/{sessionId} | terminateSession | ResponseEntity<Void>  | @PathVariable String userId, @PathVariable String sessionId, @AuthenticationPrincipal String authenticatedUserId |  | 

🎮 CONTROLLER: com.orang.userservice.controller.ContactController [/api/contacts]
🏷️  @RestController @RequestMapping("/api/contacts") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/contacts/request/{targetUserId} | sendRequest | ResponseEntity<[ContactResponse](user-service#contactresponse)>  | @AuthenticationPrincipal String userId, @PathVariable UUID targetUserId |  | 
 |   POST→ /api/contacts/block/{targetUserId} | blockUser | ResponseEntity<[ContactResponse](user-service#contactresponse)>  | @AuthenticationPrincipal String userId, @PathVariable UUID targetUserId |  | 
 |   DELETE→ /api/contacts/block/{targetUserId} | unblockUser | ResponseEntity<Void>  | @AuthenticationPrincipal String userId, @PathVariable UUID targetUserId |  | 
 |   POST→ /api/contacts/{contactId}/accept | acceptRequest | ResponseEntity<[ContactResponse](user-service#contactresponse)>  | @AuthenticationPrincipal String userId, @PathVariable UUID contactId |  | 
 |   POST→ /api/contacts/{contactId}/reject | rejectRequest | ResponseEntity<Void>  | @AuthenticationPrincipal String userId, @PathVariable UUID contactId |  | 
 |   POST→ /api/contacts/{contactId}/cancel | cancelRequest | ResponseEntity<Void>  | @AuthenticationPrincipal String userId, @PathVariable UUID contactId |  | 
 |   DELETE→ /api/contacts/{contactId} | removeContact | ResponseEntity<Void>  | @AuthenticationPrincipal String userId, @PathVariable UUID contactId |  | 
 |   GET→  | getContacts | ResponseEntity<List<[ContactResponse](user-service#contactresponse)>>  | @AuthenticationPrincipal String userId |  | 
 |   GET→ /api/contacts/pending/incoming | getIncomingRequests | ResponseEntity<List<[ContactResponse](user-service#contactresponse)>>  | @AuthenticationPrincipal String userId |  | 
 |   GET→ /api/contacts/pending/outgoing | getOutgoingRequests | ResponseEntity<List<[ContactResponse](user-service#contactresponse)>>  | @AuthenticationPrincipal String userId |  | 
 |   GET→ /api/contacts/blocked | getBlockedUsers | ResponseEntity<List<[ContactResponse](user-service#contactresponse)>>  | @AuthenticationPrincipal String userId |  | 

🔧 INTERNAL METHODS:
 | [private] | toContactResponse | [ContactResponse](user-service#contactresponse)  | [Contact](user-service#contact) contact |  | 
