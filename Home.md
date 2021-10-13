# BlueBubbles Helper Bundle (Private API)

This is the repo for the bundle containing code to perform various tasks not accessible through Apple's AppleScript, for example sending tapbacks or typing indicators.

This page will discuss the things the helper bundle supports and what knowledge we have gained by messing around with the IMCore framework. If you'd like to get started in tweak development, you should take a look at https://iphonedev.wiki/index.php/Main_Page.

## Global Functions

The following functions are defined separately and used in a few different places:

1. `getChat`:

```objective-c
// Retreive a IMChat instance from a given guid
//
// Uses the chat registry to get an existing instance of a chat based on the chat guid
+(IMChat *) getChat: (NSString *) guid {
    if(guid == nil) return nil;

    IMChat* imChat = [[IMChatRegistry sharedInstance] existingChatWithGUID: guid];
    return imChat;
}
```

2. `parseReactionType`:

```objective-c
// Helps turn a reaction "string" into the long long used by IMCore to define the reaction type
+(long long) parseReactionType:(NSString *)reactionType {
    NSString *lowerCaseType = [reactionType lowercaseString];

    DLog(@"BLUEBUBBLESHELPER: %@", lowerCaseType);

    if([@"love" isEqualToString:(lowerCaseType)]) return 2000;
    if([@"like" isEqualToString:(lowerCaseType)]) return 2001;
    if([@"dislike" isEqualToString:(lowerCaseType)]) return 2002;
    if([@"laugh" isEqualToString:(lowerCaseType)]) return 2003;
    if([@"emphasize" isEqualToString:(lowerCaseType)]) return 2004;
    if([@"question" isEqualToString:(lowerCaseType)]) return 2005;
    if([@"-love" isEqualToString:(lowerCaseType)]) return 3000;
    if([@"-like" isEqualToString:(lowerCaseType)]) return 3001;
    if([@"-dislike" isEqualToString:(lowerCaseType)]) return 3002;
    if([@"-laugh" isEqualToString:(lowerCaseType)]) return 3003;
    if([@"-emphasize" isEqualToString:(lowerCaseType)]) return 3004;
    if([@"-question" isEqualToString:(lowerCaseType)]) return 3005;
    return 0;
}
```

3. `getMessageItem`:

```objective-c
// Gets an IMMessage instance from the IMChatHistoryController using the given message GUID. This is an async process, so we use
// semaphores to convert it into a synchronous process.
+(IMMessage*) getMessageItem:(IMChat *)chat :(NSString *)actionMessageGuid {
    __block BOOL flag = NO;
    __block IMMessage* val = [[IMMessage alloc] init];
    dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
        [[IMChatHistoryController sharedInstance] loadMessageWithGUID:(actionMessageGuid) completionBlock:^(IMMessage *message) {
            DLog(@"BLUEBUBBLESHELPER: Got message for guid %@", actionMessageGuid);
            val = message;
            flag = YES;
        }];
    });
    while (CFRunLoopRunInMode(kCFRunLoopDefaultMode, 0, true) && !flag) {};
    return val;
}
```

## Reactions

Requires the following args: chat GUID, message to place the reaction on, and the reaction type (`like`, `emphasize`, etc).

JSON read by the bundle: `{"event":"send-reaction","data":"<chat GUID>,<message GUID>,<reaction string>"}`.

```objective-c
        // find the chat object
        IMChat *chat = [BlueBubblesHelper getChat: <chat GUID>];
        if(chat != nil) {
            //Map the reaction type
            long long reactionLong = [BlueBubblesHelper parseReactionType:(<reaction string>)];

            // Get the message object and then the message items
            IMMessage *message = [BlueBubblesHelper getMessageItem:(chat) :(<message GUID>)];
            IMMessageItem *imMessage = (IMMessageItem *)message._imMessageItem;
            NSObject *items = imMessage._newChatItems;
            IMChatItem *item;
            // sometimes items is an array so we need to account for that
            if ([items isKindOfClass:[NSArray class]]) {
                for(IMChatItem* imci in (NSArray *)items) {
                    // find the first item with our message GUID
                    if([imci._item.guid isEqualToString:(<message GUID>)]) {

                        DLog(@"BLUEBUBBLESHELPER: %@", <message GUID>);

                        item = imci;
                    }
                }
            } else {
                item = (IMChatItem *)items;
            }
            //Build the message summary
            // amc stands for associated message content, ams stands for associated message summary. This is what gets included
            // in the subtitle of the chat title, e.g. "You liked "test message"". The ams would be "test message".
            NSDictionary *messageSummary = @{@"amc":@1,@"ams":[imMessage body].string};

            DLog(@"BLUEBUBBLESHELPER: Reaction Long: %lld", reactionLong);
            // Send the tapback
            // check if the body happens to be an object (ie an attachment) and send the tapback accordingly to show the proper summary
            // when it is an attachment, we don't want to specify summary info so the summary ends up being "You liked an attachment".
            NSData *dataenc = [[imMessage body].string dataUsingEncoding:NSNonLossyASCIIStringEncoding];
            NSString *encodevalue = [[NSString alloc]initWithData:dataenc encoding:NSUTF8StringEncoding];
            // "\ufffc" is the UTF-8 encoded string value for [imMessage body].string when the message is an attachment
            if ([encodevalue isEqualToString:@"\\ufffc"]) {
                [chat sendMessageAcknowledgment:(reactionLong) forChatItem:(item) withMessageSummaryInfo:(@{})];
            } else {
                [chat sendMessageAcknowledgment:(reactionLong) forChatItem:(item) withMessageSummaryInfo:(messageSummary)];
            }

            DLog(@"BLUEBUBBLESHELPER: sent reaction");
        }
```

Coding this on Big Sur required a lot of trial and error. The `_newChatItems` being either an object or an array was interesting and definitely something to watch out for.

## Typing Indicators

#### Start / Stop Typing:

Requires the following args: chat GUID.

JSON read by the bundle: `{"event":"start-typing","data":"<chat GUID>"}` or `{"event":"stop-typing","data":"<chat GUID>"}`.

```objective-c
        // Get the IMChat instance for the guid specified in eventData
        IMChat *chat = [BlueBubblesHelper getChat: <chat GUID>];
        if(chat != nil) {
            // If the IMChat instance is not null, start typing
            [chat setLocalUserIsTyping:YES];
            // stop typing by setting NO instead
        }
```

#### Check if the other user is typing:

Requires the following args: chat GUID.

JSON read by the bundle: `{"event":"check-typing-status","data":"<chat GUID>"}`.

```objective-c
    // get the chat
    IMChat *chat = [BlueBubblesHelper getChat: <chat GUID>];
    // Send out the correct response over the tcp socket
    if(chat.lastIncomingMessage.isTypingMessage == YES) {
        DLog(@"BLUEBUBBLESHELPER: %@ started typing", guid);
    } else {
        DLog(@"BLUEBUBBLESHELPER: %@ stopped typing", guid);
    }
```

These methods are pretty self-explanatory.

## Mark Chat Read

Requires the following args: chat GUID.

JSON read by the bundle: `{"event":"mark-chat-read","data":"<chat GUID>"}`.

```objective-c
        // Get the chat
        IMChat *chat = [BlueBubblesHelper getChat: <chat GUID>];
        if(chat != nil) {
            // If the IMChat instance is not null, mark everything as read
            [chat markAllMessagesAsRead];
        }
```

## Group Chat Methods

#### Set GC Name:

Requires the following args: chat GUID, new GC name.

JSON read by the bundle: `{"event":"set-display-name","data":"<chat GUID>,<new name>"}`.

```objective-c
        IMChat *chat = [BlueBubblesHelper getChat: <chat GUID>];
        if(chat != nil) {
            // Set the display name
            [chat _setDisplayName:(<new name>)];
        }
```

#### Add or Remove Participants:

Requires the following args: chat GUID, participant address (e.g. `+1 (123) 456-7890`).

JSON read by the bundle: `{"event":"add-participant","data":"<chat GUID>,<participant address>"}` or `{"event":"remove-participant","data":"<chat GUID>,<participant address>"}`.

```objective-c
        IMChat *chat = [BlueBubblesHelper getChat: <chat GUID>];
        // this technically returns an array but it will be length 1 99% of the time
        NSArray<IMHandle*> *handles = [[IMHandleRegistrar sharedInstance] getIMHandlesForID:(<participant address>)];
        // make sure we can actually add the person to this chat (in case the address is not imessage compatible)
        if(chat != nil && [chat canAddParticipants:(handles)]) {
            // to add a participant:
            // reason is just an arbitrary value, we don't know what it is used for
            [chat inviteParticipantsToiMessageChat:(handles) reason:(0)];
            // to remove a participant:
            [chat removeParticipantsFromiMessageChat:(handles) reason:(0)];
        }        
```

## Send Replies

Requires the following args: chat GUID, message being replied to, reply text.

JSON read by the bundle: `{"event":"send-reply","data":"<chat GUID>,<message GUID>,<reply text>"}`.

```objective-c
        // find the chat and message objects
        IMChat *chat = [BlueBubblesHelper getChat: <chat GUID>];
        IMMessage *message = [BlueBubblesHelper getMessageItem:(chat) :(<message GUID>)];
        // extract the IMMessagePartChatItem from the IMMessage
        IMMessageItem *messageItem = (IMMessageItem *)message._imMessageItem;
        IMMessagePartChatItem *item = (IMMessagePartChatItem *)messageItem._newChatItems;
        // Create the thread identifier. This is essential to the reply functionality working properly, it is what
        // iMessage uses to identify a message as a "reply" and then associate it with the correct message
        NSString *identifier = IMCreateThreadIdentifierForMessagePartChatItem(item);
        DLog(@"BLUEBUBBLESHELPER: Thread ID: %@", identifier);
        // set up the message itself with the text, flags, and thread identifier, and finally send it
        NSMutableAttributedString *attributedString = [[NSMutableAttributedString alloc] initWithString: <reply text>];
        IMMessage *messageToSend = [[IMMessage alloc] init];
        messageToSend.text = attributedString;
        // this value is arbitrary, other values may work as well
        messageToSend.flags = 100005;
        messageToSend.threadIdentifier = identifier;
        [chat sendMessage:(messageToSend)];
```

## Send Message Effects

Requires the following args: chat GUID, message text, and effect bundle ID.

JSON read by the bundle: `{"event":"send-effect","data":"<chat GUID>,<message text>,<effect bundle ID>"}`.

```objective-c
        // find the chat
        IMChat *chat = [BlueBubblesHelper getChat: <chat GUID>];
        // set up the message itself with the text, flags, and message effect, and finally send it
        NSMutableAttributedString *attributedString = [[NSMutableAttributedString alloc] initWithString: <message text>];
        IMMessage *messageToSend = [[IMMessage alloc] init];
        messageToSend.text = attributedString;
        // this value is arbitrary, other values may work as well
        messageToSend.flags = 100005;
        messageToSend.expressiveSendStyleID = <effect bundle ID>;
        [chat sendMessage:(messageToSend)];
```

## Send Messages with Subjects

Requires the following args: chat GUID, message text, and message subject.

JSON read by the bundle: `{"event":"send-subject","data":"<chat GUID>,<message text>,<message subject>"}`.

```objective-c
        // find the chat
        IMChat *chat = [BlueBubblesHelper getChat: <chat GUID>];
        // set up the message itself with the text, flags, and message subject, and finally send it
        NSMutableAttributedString *attributedString = [[NSMutableAttributedString alloc] initWithString: <message text>];
        IMMessage *messageToSend = [[IMMessage alloc] init];
        messageToSend.text = attributedString;
        // this value is arbitrary, other values may work as well
        messageToSend.flags = 100005;
        NSMutableAttributedString *attributedStringSubject = [[NSMutableAttributedString alloc] initWithString: eventDataArr[2]];
        messageToSend = [messageToSend initWithSender:(nil) time:(nil) text:(attributedString) messageSubject:(attributedStringSubject) fileTransferGUIDs:(nil) flags:(100005) error:(nil) guid:(nil) subject:(nil)];
        [chat sendMessage:(messageToSend)];
```

## Update Chat Pinned Status

Requires the following args: chat GUID.

JSON read by the bundle: `{"event":"update-chat-pinned","data":"<chat GUID>"}`.

```objective-c
        // get the chat
        IMChat *chat = [BlueBubblesHelper getChat: <chat GUID>];
        // if the chat is pinned, unpin it, otherwise pin it
        if (!chat.isPinned) {
            // get the pinned conversation set, make it mutable, and then add the chat to be pinned
            NSArray* arr = [[[IMPinnedConversationsController sharedInstance] pinnedConversationIdentifierSet] array];
            NSMutableArray<NSString*>* chatArr = [[NSMutableArray alloc] initWithArray:(arr)];
            [chatArr addObject:(chat.pinningIdentifier)];
            NSArray<NSString*>* finalArr = [chatArr copy];
            // update the pinned conversation array
            IMPinnedConversationsController* controller = [IMPinnedConversationsController sharedInstance];
            // contextMenu is an arbitrary value, other values may work as well
            [controller setPinnedConversationIdentifiers:(finalArr) withUpdateReason:(@"contextMenu")];
        } else {
            // get the pinned conversation set, make it mutable, and then remove the chat to be unpinned
            NSArray* arr = [[[IMPinnedConversationsController sharedInstance] pinnedConversationIdentifierSet] array];
            NSMutableArray<NSString*>* chatArr = [[NSMutableArray alloc] initWithArray:(arr)];
            [chatArr removeObject:(chat.pinningIdentifier)];
            NSArray<NSString*>* finalArr = [chatArr copy];
            // update the pinned conversation array
            IMPinnedConversationsController* controller = [IMPinnedConversationsController sharedInstance];
            // contextMenu is an arbitrary value, other values may work as well
            [controller setPinnedConversationIdentifiers:(finalArr) withUpdateReason:(@"contextMenu")];
        }
```

That's all we've been able to accomplish so far, but hopefully it gave you some insight on how tweak development works and how to create your own implementations! Feel free to let us know if you'd like to add anything or have questions (join our Discord at https://discord.gg/4F7nbf3!)