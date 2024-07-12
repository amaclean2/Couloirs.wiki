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
|`type`|[MessageType.verifyUser](#message-types)| |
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
|`type`|[MessageType.getAllConversations](#message-types)| |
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
|`type`|[MessageType.getConversation](#message-types)| |
|`conversationId`|Int|The id for the conversation to select|
|`token`|String|The jwt user token returned when logging in|

# Receiving Message Types

These are all the message bodies that might be received

```javascript
response: {
  conversations: Any,
  messages: Any,
  conversation: Any,
  message: Any,
  connected: Boolean,
  userAdded: Boolean,
  conversationId: Int
}
```

## Message Types

```javascript
enum('verifyUser' | 'getAllConversations' | 'getConversation' | 'createNewConversation' | 'sendMessage' | 'addUserToConversation' )
```

