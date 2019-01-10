Allowed methods:

|Method|Allowed type|response|
|:--|:--|:--|
|add|AddStickerToSetMethod|bool|
|answer|AnswerCallbackQueryMethod, AnswerInlineQueryMethod, AnswerPreCheckoutQueryMethod, AnswerShippingQueryMethod|bool|
|create|CreateNewStickerSetMethod|bool|
|delete|DeleteChatPhotoMethod, DeleteChatStickerSetMethod, DeleteMessageMethod, DeleteStickerFromSetMethod, DeleteWebhookMethod|bool|
|edit|EditMessageCaptionMethod, EditMessageLiveLocationMethod, EditMessageMediaMethod, EditMessageReplyMarkupMethod, EditMessageTextMethod|bool|
|forward|ForwardMethod|MessageType|
|kick|KickChatMemberMethod|bool|
|leave|LeaveChatMethod|bool|
|pin|PinChatMessageMethod|bool|
|promote|PromoteChatMemberMethod|bool|
|restrict|RestrictChatMemberMethod|bool|
|send|SendPhotoMethod, SendAudioMethod, SendDocumentMethod, SendVideoMethod, SendAnimationMethod, SendVoiceMethod, SendVideoNoteMethod, SendGameMethod, SendInvoiceMethod, SendLocationMethod, SendVenueMethod, SendContactMethod, SendStickerMethod, SendMessageMethod|MessageType|
|set|SetChatDescriptionMethod, SetChatPhotoMethod, SetChatStickerSetMethod, SetChatTitleMethod, SetGameScoreMethod, SetStickerPositionInSetMethod, SetWebhookMethod, SetPassportDataErrorsMethod|bool|
|stop|StopMessageLiveLocationMethod||
|unban|UnbanChatMemberMethod||
|unpin|UnpinChatMessageMethod||
|upload|uploadStickerFile|FileType|
|exportChatInviteLink|||
|sendChatAction|||
|getUpdates|V|B|
|getMe|V|B|
|getUserProfilePhotos|V|B|
|getWebhookInfo|V|B|
|getChatMembersCount|V|B|
|getChat|V|B|
|getChatAdministrators|V|B|
|getChatMember|V|B|
|getGameHighScores|V|B|
|getStickerSet|V|B|
|sendMediaGroup|V|B|
|getAbsoluteFilePath|V|B|
|call|V|B|