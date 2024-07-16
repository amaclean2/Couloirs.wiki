# Message Types

```javascript
enum('verifyUser' | 'getAllConversations' | 'getConversation' | 'createNewConversation' | 'sendMessage' | 'addUserToConversation' )
```

# Conversation List Object

```javascript
[<conversation_id>: ConversationObject]
```

# Message Object

```javascript
{
  display_name: String?,
  message_body: String,
  data_reference: String?,
  date_created: Int,
  user_id: Int,
  conversation_id: Int,
}
```

|Key|Type|Description|
|--|--|--|
|`sender_name`|String| |
|`message_body`|String|Content of the message|
|`data_reference`|String|Any external data referenced in the message|
|`user_id`|Int|Id of the sending user|
|`conversation_id`|Int|Id of the conversation it applies to|

>[!Note]
> The `display_name` property will not exist on a message coming back when it was added to the conversation.

# Conversation Object

```javascript
{
  users: ShortUser[],
  conversation_id: Int,
  conversation_name: String?,
  last_message: String,
  unread: Boolean
}
```

|Key|Type|Description|
|--|--|--|
|`conversation_id`|Int|Unique id defining the conversation|
|`conversation_name`|String|If there is one, the name of the conversation|
|`users`|[ShortUser](https://github.com/amaclean2/Rivers/wiki/User-Objects#short-user)| |
|`last_message`|String|The last message sent in the conversation|
|`unread`|Boolean|Whether the conversation is read by the current user|