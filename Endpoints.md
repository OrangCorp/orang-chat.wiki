
🎮 CONTROLLER: com.orang.chatservice.controller.PresenceController
🏷️  @Controller @RequiredArgsConstructor @Slf4j

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   WS→ /presence.heartbeat | handleHeartbeat | void  | Principal userPrincipal, StompHeaderAccessor accessor | null | 

🎮 CONTROLLER: com.orang.chatservice.controller.ChatController
🏷️  @Slf4j @Controller @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   WS→ /chat.send | processMessage | void  | @Payload [ChatMessagePayload](shared-library#chatmessagepayload) message | null | 

🔧 INTERNAL METHODS:
 | [private] | shouldRouteToGroupTopic | boolean  | [ChatMessagePayload](shared-library#chatmessagepayload) message | null | 
 | [private] | isValidPayload | boolean  | [ChatMessagePayload](shared-library#chatmessagepayload) message | null | 

🎮 CONTROLLER: com.orang.notificationservice.controller.PushSubscriptionController [/api/push]
🏷️  @RestController @RequestMapping("/api/push") @RequiredArgsConstructor @Slf4j

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→ /api/push/vapid-public-key | getVapidPublicKey | ResponseEntity<[VapidKeyResponse](notification-service#vapidkeyresponse)>  |  | null | 
 |   POST→ /api/push/subscribe | subscribe | ResponseEntity<[PushSubscriptionResponse](notification-service#pushsubscriptionresponse)>  | @Valid @RequestBody SubscribeRequest request, @AuthenticationPrincipal String userId, @RequestHeader(value="User-Agent", required=false) String userAgent | null | 
 |   DELETE→ /api/push/unsubscribe | unsubscribe | ResponseEntity<Void>  | @RequestParam String endpoint, @AuthenticationPrincipal String userId | null | 
 |   GET→ /api/push/subscriptions | getSubscriptions | ResponseEntity<List<[PushSubscriptionResponse](notification-service#pushsubscriptionresponse)>>  | @AuthenticationPrincipal String userId | null | 

🎮 CONTROLLER: com.orang.notificationservice.controller.NotificationPreferencesController [/api/conversations/{conversationId}/notifications]
🏷️  @RestController @RequestMapping("/api/conversations/{conversationId}/notifications") @RequiredArgsConstructor @Slf4j

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/conversations/{conversationId}/notifications/mute | mute | ResponseEntity<Void>  | @PathVariable UUID conversationId, @RequestBody(required=false) [MuteRequest](notification-service#muterequest) request, @AuthenticationPrincipal String userId | null | 
 |   POST→ /api/conversations/{conversationId}/notifications/unmute | unmute | ResponseEntity<Void>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String userId | null | 
 |   GET→  | getPreferences | ResponseEntity<[NotificationPreferencesResponse](notification-service#notificationpreferencesresponse)>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String userId | null | 

🎮 CONTROLLER: com.orang.authservice.controller.AuthController [/api/auth]
🏷️  @RestController @RequestMapping("/api/auth") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/auth/register | register | ResponseEntity<[RegistrationResponse](auth-service#registrationresponse)>  | @Valid @RequestBody [RegisterRequest](auth-service#registerrequest) request | null | 
 |   POST→ /api/auth/login | login | ResponseEntity<[AuthResponse](auth-service#authresponse)>  | @Valid @RequestBody [LoginRequest](auth-service#loginrequest) request | null | 
 |   POST→ /api/auth/logout | logout | ResponseEntity<Void>  | @RequestHeader("Authorization") String authHeader | null | 
 |   POST→ /api/auth/refresh | refreshToken | ResponseEntity<[AuthResponse](auth-service#authresponse)>  | @Valid @RequestBody [RefreshRequest](auth-service#refreshrequest) refreshToken | null | 
 |   POST→ /api/auth/verify-email | verifyEmail | ResponseEntity<[AuthResponse](auth-service#authresponse)>  | @Valid @RequestBody [VerifyEmailRequest](auth-service#verifyemailrequest) request | null | 
 |   POST→ /api/auth/resend-verification | resendVerification | ResponseEntity<Void>  | @Valid @RequestBody [ResendVerificationRequest](auth-service#resendverificationrequest) request | null | 
 |   POST→ /api/auth/forgot-password | forgotPassword | ResponseEntity<Void>  | @Valid @RequestBody [ForgotPasswordRequest](auth-service#forgotpasswordrequest) request | null | 
 |   GET→ /api/auth/reset-password/validate | validateResetToken | ResponseEntity<Void>  | @RequestParam String token | null | 
 |   POST→ /api/auth/reset-password | resetPassword | ResponseEntity<Void>  | @Valid @RequestBody [ResetPasswordRequest](auth-service#resetpasswordrequest) request | null | 

🎮 CONTROLLER: com.orang.messageservice.controller.MessageController [/api/messages]
🏷️  @Slf4j @RestController @RequestMapping("/api/messages") @RequiredArgsConstructor @Validated

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→ /api/messages/{conversationId} | getChatHistory | ResponseEntity<Page<MessageResponse>>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId, @Valid [PageRequestDto](message-service#pagerequestdto) pageRequest | null | 
 |   GET→ /api/messages/{conversationId}/search | searchMessages | ResponseEntity<Page<[MessageSearchResponse](message-service#messagesearchresponse)>>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId, @RequestParam("q") String query, @Valid [PageRequestDto](message-service#pagerequestdto) pageRequest | null | 
 |   GET→ /api/messages/{conversationId}/around/{messageId} | getMessagesAround | ResponseEntity<[MessagesAroundResponse](message-service#messagesaroundresponse)>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId, @PathVariable UUID messageId, @RequestParam(defaultValue="50") int size | null | 
 |   POST→  | sendMessage | ResponseEntity<MessageResponse>  | @Valid @RequestBody [CreateMessageRequest](message-service#createmessagerequest) request, @AuthenticationPrincipal String myUserId | null | 
 |   PUT→ /api/messages/{messageId} | editMessage | ResponseEntity<MessageResponse>  | @PathVariable UUID messageId, @Valid @RequestBody [EditMessageRequest](message-service#editmessagerequest) request, @AuthenticationPrincipal String myUserId | null | 
 |   DELETE→ /api/messages/{messageId} | deleteMessage | ResponseEntity<Void>  | @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId | null | 
 |   GET→ /api/messages/mentions | getMyMentions | ResponseEntity<Page<MessageResponse>>  | @RequestParam(required=false) UUID conversationId, @RequestParam(defaultValue="0") int page, @RequestParam(defaultValue="20") int size, @AuthenticationPrincipal String myUserId | null | 

🎮 CONTROLLER: com.orang.messageservice.controller.PinnedMessageController [/api/conversations/{conversationId}/pins]
🏷️  @Slf4j @RestController @RequestMapping("/api/conversations/{conversationId}/pins") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/conversations/{conversationId}/pins/{messageId} | pinMessage | ResponseEntity<Void>  | @PathVariable UUID conversationId, @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId | null | 
 |   DELETE→ /api/conversations/{conversationId}/pins/{messageId} | unpinMessage | ResponseEntity<Void>  | @PathVariable UUID conversationId, @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId | null | 
 |   GET→  | getPinnedMessages | ResponseEntity<[PinnedMessagesResponse](message-service#pinnedmessagesresponse)>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId | null | 
 |   GET→ /api/conversations/{conversationId}/pins/{messageId} | isPinned | ResponseEntity<Boolean>  | @PathVariable UUID conversationId, @PathVariable UUID messageId | null | 

🎮 CONTROLLER: com.orang.messageservice.controller.ReadReceiptController [/api/conversations/{conversationId}/read]
🏷️  @Slf4j @RestController @RequestMapping("/api/conversations/{conversationId}/read") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/conversations/{conversationId}/read/{messageId} | markAsRead | ResponseEntity<Void>  | @PathVariable UUID conversationId, @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId | null | 
 |   GET→ /api/conversations/{conversationId}/read/unread-count | getUnreadCount | ResponseEntity<Long>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId | null | 
 |   GET→  | getReadReceipt | ResponseEntity<[ReadReceiptResponse](message-service#readreceiptresponse)>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId | null | 

🎮 CONTROLLER: com.orang.messageservice.controller.AttachmentController [/api/attachments]
🏷️  @RestController @RequestMapping("/api/attachments") @RequiredArgsConstructor @Slf4j

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/attachments/upload | uploadAttachment | ResponseEntity<[AttachmentResponse](message-service#attachmentresponse)>  | @RequestParam("file") MultipartFile file, @RequestParam("conversationId") UUID conversationId, @AuthenticationPrincipal String myUserId | null | 
 |   GET→ /api/attachments/{attachmentId} | getAttachment | ResponseEntity<[AttachmentResponse](message-service#attachmentresponse)>  | @PathVariable UUID attachmentId, @AuthenticationPrincipal String userIdStr | null | 
 |   GET→ /api/attachments/{attachmentId}/download | downloadAttachment | ResponseEntity<?>  | @PathVariable UUID attachmentId, @AuthenticationPrincipal String userId | null | 
 |   GET→ /api/attachments/{attachmentId}/thumbnail | downloadThumbnail | ResponseEntity<?>  | @PathVariable UUID attachmentId, @AuthenticationPrincipal String userId | null | 
 |   DELETE→ /api/attachments/{attachmentId} | deleteAttachment | ResponseEntity<Void>  | @PathVariable UUID attachmentId, @AuthenticationPrincipal String userIdStr | null | 

🔧 INTERNAL METHODS:
 | [private] | toResponse | [AttachmentResponse](message-service#attachmentresponse)  | [Attachment](message-service#attachment) attachment | null | 

🎮 CONTROLLER: com.orang.messageservice.controller.ConversationController [/api/conversations]
🏷️  @RestController @RequestMapping("/api/conversations") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→  | getConversations | ResponseEntity<List<ConversationResponse>>  | @AuthenticationPrincipal String userId | null | 
 |   POST→ /api/conversations/direct/{targetUserId} | getOrCreateDirectChat | ResponseEntity<ConversationResponse>  | @AuthenticationPrincipal String myUserId, @PathVariable UUID targetUserId | null | 
 |   POST→ /api/conversations/group | createGroupChat | ResponseEntity<ConversationResponse>  | @AuthenticationPrincipal String myUserId, @Valid @RequestBody [CreateGroupRequest](message-service#creategrouprequest) request | null | 
 |   POST→ /api/conversations/{conversationId}/participants | addParticipants | ResponseEntity<ConversationResponse>  | @AuthenticationPrincipal String myUserId, @PathVariable UUID conversationId, @Valid @RequestBody [AddParticipantsRequest](message-service#addparticipantsrequest) request | null | 
 |   DELETE→ /api/conversations/{conversationId}/participants/{userId} | removeParticipant | ResponseEntity<Void>  | @PathVariable UUID conversationId, @PathVariable UUID userId, @AuthenticationPrincipal String myUserId | null | 
 |   POST→ /api/conversations/{conversationId}/leave | leaveConversation | ResponseEntity<Void>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId | null | 
 |   PUT→ /api/conversations/{conversationId} | renameConversation | ResponseEntity<ConversationResponse>  | @PathVariable UUID conversationId, @RequestBody @Valid [RenameConversationRequest](message-service#renameconversationrequest) request, @AuthenticationPrincipal String myUserId | null | 
 |   POST→ /api/conversations/{conversationId}/participants/{userId}/promote | promoteParticipant | ResponseEntity<ConversationResponse>  | @PathVariable UUID conversationId, @PathVariable UUID userId, @AuthenticationPrincipal String myUserId | null | 
 |   POST→ /api/conversations/{conversationId}/participants/{userId}/demote | demoteParticipant | ResponseEntity<ConversationResponse>  | @PathVariable UUID conversationId, @PathVariable UUID userId, @AuthenticationPrincipal String myUserId | null | 
 |   DELETE→ /api/conversations/{conversationId} | deleteConversation | ResponseEntity<Void>  | @PathVariable UUID conversationId, @AuthenticationPrincipal String myUserId | null | 

🎮 CONTROLLER: com.orang.messageservice.controller.ReactionController [/api/messages/{messageId}/reactions]
🏷️  @Slf4j @RestController @RequestMapping("/api/messages/{messageId}/reactions") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/messages/{messageId}/reactions/{reactionType} | toggleReaction | ResponseEntity<Map<ReactionType,Long>>  | @PathVariable UUID messageId, @PathVariable [ReactionType](message-service#reactiontype) reactionType, @AuthenticationPrincipal String myUserId | null | 
 |   GET→  | getReactions | ResponseEntity<Map<ReactionType,Long>>  | @PathVariable UUID messageId | null | 
 |   GET→ /api/messages/{messageId}/reactions/mine | getMyReaction | ResponseEntity<Optional<[ReactionType](message-service#reactiontype)>>  | @PathVariable UUID messageId, @AuthenticationPrincipal String myUserId | null | 

🎮 CONTROLLER: com.orang.userservice.controller.ProfileController [/api/users]
🏷️  @RestController @RequestMapping("/api/users") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→ /api/users/{userId}/profile | getProfile | ResponseEntity<[ProfileResponse](user-service#profileresponse)>  | @PathVariable UUID userId | null | 
 |   POST→ /api/users/{userId}/profile | createProfile | ResponseEntity<[ProfileResponse](user-service#profileresponse)>  | @PathVariable UUID userId, @RequestParam String displayName | null | 
 |   PUT→ /api/users/{userId}/profile | updateProfile | ResponseEntity<[ProfileResponse](user-service#profileresponse)>  | @PathVariable UUID userId, @Valid @RequestBody [UpdateProfileRequest](user-service#updateprofilerequest) profile | null | 
 |   GET→ /api/users/search | searchProfiles | ResponseEntity<List<[ProfileResponse](user-service#profileresponse)>>  | @RequestParam String query | null | 
 |   POST→ /api/users/batch | getProfilesByIds | ResponseEntity<Map<UUID,UserSummaryDto>>  | @Valid @RequestBody [BatchUserRequest](user-service#batchuserrequest) request | null | 

🎮 CONTROLLER: com.orang.userservice.controller.PresenceController [/api/users]
🏷️  @RestController @RequestMapping("/api/users") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   GET→ /api/users/{userId}/status | getUserStatus | ResponseEntity<[UserStatusResponse](user-service#userstatusresponse)>  | @PathVariable String userId | null | 
 |   POST→ /api/users/status/batch | getBatchStatus | ResponseEntity<List<[UserStatusResponse](user-service#userstatusresponse)>>  | @Valid @RequestBody [BatchStatusRequest](user-service#batchstatusrequest) request | null | 
 |   GET→ /api/users/{userId}/last-seen | getLastSeen | ResponseEntity<[LastSeenResponse](user-service#lastseenresponse)>  | @PathVariable String userId | null | 
 |   GET→ /api/users/{userId}/sessions | getUserSessions | ResponseEntity<List<[SessionInfoResponse](user-service#sessioninforesponse)>>  | @PathVariable String userId | null | 
 |   DELETE→ /api/users/{userId}/sessions/{sessionId} | terminateSession | ResponseEntity<Void>  | @PathVariable String userId, @PathVariable String sessionId, @AuthenticationPrincipal String authenticatedUserId | null | 

🎮 CONTROLLER: com.orang.userservice.controller.ContactController [/api/contacts]
🏷️  @RestController @RequestMapping("/api/contacts") @RequiredArgsConstructor

 ###🔌 ENDPOINTS:
|Function Name | Endpoint | Return | Arguments | Comment |
|------|-------|------|-------------|-------------|
 |   POST→ /api/contacts/request/{targetUserId} | sendRequest | ResponseEntity<[ContactResponse](user-service#contactresponse)>  | @AuthenticationPrincipal String userId, @PathVariable UUID targetUserId | restriction: requester and requestee must be different users | 
 |   POST→ /api/contacts/block/{targetUserId} | blockUser | ResponseEntity<[ContactResponse](user-service#contactresponse)>  | @AuthenticationPrincipal String userId, @PathVariable UUID targetUserId | null | 
 |   DELETE→ /api/contacts/block/{targetUserId} | unblockUser | ResponseEntity<Void>  | @AuthenticationPrincipal String userId, @PathVariable UUID targetUserId | null | 
 |   POST→ /api/contacts/{contactId}/accept | acceptRequest | ResponseEntity<[ContactResponse](user-service#contactresponse)>  | @AuthenticationPrincipal String userId, @PathVariable UUID contactId | null | 
 |   POST→ /api/contacts/{contactId}/reject | rejectRequest | ResponseEntity<Void>  | @AuthenticationPrincipal String userId, @PathVariable UUID contactId | null | 
 |   POST→ /api/contacts/{contactId}/cancel | cancelRequest | ResponseEntity<Void>  | @AuthenticationPrincipal String userId, @PathVariable UUID contactId | null | 
 |   DELETE→ /api/contacts/{contactId} | removeContact | ResponseEntity<Void>  | @AuthenticationPrincipal String userId, @PathVariable UUID contactId | null | 
 |   GET→  | getContacts | ResponseEntity<List<[ContactResponse](user-service#contactresponse)>>  | @AuthenticationPrincipal String userId | null | 
 |   GET→ /api/contacts/pending/incoming | getIncomingRequests | ResponseEntity<List<[ContactResponse](user-service#contactresponse)>>  | @AuthenticationPrincipal String userId | null | 
 |   GET→ /api/contacts/pending/outgoing | getOutgoingRequests | ResponseEntity<List<[ContactResponse](user-service#contactresponse)>>  | @AuthenticationPrincipal String userId | null | 
 |   GET→ /api/contacts/blocked | getBlockedUsers | ResponseEntity<List<[ContactResponse](user-service#contactresponse)>>  | @AuthenticationPrincipal String userId | null | 

🔧 INTERNAL METHODS:
 | [private] | toContactResponse | [ContactResponse](user-service#contactresponse)  | [Contact](user-service#contact) contact | null | 
