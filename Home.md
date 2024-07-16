Welcome to the Couloirs wiki!

This is here to describe how to use the Sunday Peak Websocket

Connection Information:
```bash
url: wss://api.sundaypeak.com

binaryType = blob
```

> [!Important]
> If the client side of the connection is native, then an `apnsDeviceToken` is required. This ensures the client can get notifications from the server if they have notifications turned on.
> The connection will close if a token could not be found.

***

These are a list of message types that can be sent to the websocket server. Each message is a stringified object containing the message type and the actual content as well as a user token.  
The user token should have been stored when the user logged in. Include this token in the message any time a message is sent to verify the sender.

# Sending Message Types

These are all the types of outgoing messages that can be sent.

## Verify User

This message is the first thing sent to the server when a new connection is made. This will allow for a trusted user to be verified on both the server and client side.

Body:
```javascript
JSON.stringify({
  type: 'verifyUser',
  token: UserToken,
  deviceToken?: apnsDeviceToken
})
```

|Key|Type|Description|
|--|--|--|
|`type`|[MessageType.verifyUser](https://github.com/amaclean2/Couloirs/wiki/Conversation-Objects#message-types)| |
|`token`|String|The jwt user token returned when logging in|
|`deviceToken`|String?|The token used to send notifications to devices|

## Get All Conversations

Gets all the conversations relevant to the current user. This populates a conversations list  

> [!NOTE]
> On native devices these conversations might be able to be saved locally on the device so a request doesn't have to be made each time...  Just something to think about

Body:
```javascript
JSON.stringify({
  type: 'getAllConversations',
  token: UserToken,
})
```

|Key|Type|Description|
|--|--|--|
|`type`|[MessageType.getAllConversations](https://github.com/amaclean2/Couloirs/wiki/Conversation-Objects#message-types)| |
|`token`|String|The jwt user token returned when logging in|

## Get Specific Conversation

When a specific conversation is selected, this message signifies a request to get all the information relevant to that conversation and this particular user.

Body:
```javascript
JSON.stringify({
  type: 'getConversation',
  conversationId: Int,
  token: UserToken
})
```

|Key|Type|Description|
|--|--|--|
|`type`|[MessageType.getConversation](https://github.com/amaclean2/Couloirs/wiki/Conversation-Objects#message-types)| |
|`conversationId`|Int|The id for the conversation to select|
|`token`|String|The jwt user token returned when logging in|

## Create a New Conversation

Send a message to the server requesting a new conversation be created.

Body:
```javascript
JSON.stringify({
  type: 'createNewConversation',
  userIds: UserId[]
  token: UserToken
})
```

|Key|Type|Description|
|--|--|--|
|`type`|[MessageType.createNewConversation](https://github.com/amaclean2/Couloirs/wiki/Conversation-Objects#message-types)| |
|`userIds`|Int[]|A list of the users to be added to the conversation|
|`token`|String|The jwt user token returned when logging in|

## Send a Message

Send a message the server, adding a new message to the conversation.

Body:
```javascript
JSON.stringify({
  type: 'createNewConversation',
  messageBody: String,
  conversationId: Int,
  senderName: String,
  token: UserToken
})
```

|Key|Type|Description|
|--|--|--|
|`type`|[MessageType.sendMessage](https://github.com/amaclean2/Couloirs/wiki/Conversation-Objects#message-types)| |
|`messageBody`|String|The content of the message excluding any attachments|
|`conversationId`|Int|The id of the conversation to attach the message to|
|`senderName`|String|The sender of the message|
|`token`|String|The jwt user token returned when logging in|

>[!NOTE]
> Maybe `senderName` should be `senderId` so that a [ShortUser](https://github.com/amaclean2/Rivers/wiki/User-Objects#short-user) object could be returned with the sender of the message.

## Add a User to a Conversation

If a conversation already exists between users and a new user is to be added, send this message to request the change.

Body:
```javascript
JSON.stringify({
  type: 'addUserToConversation',
  conversationId: Int,
  userId: Int,
  token: UserToken
})
```

|Key|Type|Description|
|--|--|--|
|`type`|[MessageType.addUserToConversation](https://github.com/amaclean2/Couloirs/wiki/Conversation-Objects#message-types)| |
|`conversationId`|Int|The id of the conversation|
|`userId`|Int|The new user|
|`token`|String|The jwt user token returned when logging in|

# Receiving Message Types

These are all the message bodies that might be received

```javascript
response: {
  conversations: [ConversationId, Conversation],
  messages: Message[],
  conversation: Conversation,
  message: Message,
  connected: Boolean,
  userAdded: Boolean
}
```

|Key|Type|Description|
|--|--|--|
|`conversations`|[ConversationListObject](https://github.com/amaclean2/Couloirs/wiki/Conversation-Objects#conversation-list-object)|Each key is a `conversationId` and the value is the conversation object|
|`messages`|[Message](https://github.com/amaclean2/Couloirs/wiki/Conversation-Objects#message-object)[]|A list of message objects|
|`conversation`|[Conversation](https://github.com/amaclean2/Couloirs/wiki/Conversation-Objects#conversation-object)| |
|`message`|[Message](https://github.com/amaclean2/Couloirs/wiki/Conversation-Objects#message-object)| |
|`connected`|Boolean| |
|`userAdded`|Boolean| |

## Connected

The `connected` boolean is returned to the client when a user is successfully connected

## Messages

The `messages` object contains all the messages relevant to a current conversation. This is returned when a conversation is requested

## Conversation

`conversation` is the response when a new conversation is added. This will trigger a message being blast out to every connected user to that conversation, and will add the conversation to the cached list of active conversations

> [!Important]
> When `conversation` is returned in a response from the server, it will be accompanied by `conversation_exists`, a boolean describing whether the conversation was found in the database and returned or whether a new conversation was created.

## Message

When a user sends a message it will be saved in the database and then sent back to every connected user in the conversation

## User Added

`userAdded` is a boolean saying the new user was added to the conversation. This user will be added to the list of recipients that will receive messages for that conversation

