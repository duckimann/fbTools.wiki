```fbTools.conversation.chat(obj)```

Object | Type | Description
-|-|-
audio | Integer (Optional) | ID of audio
emoji | String (Optional) | Emoji like this "😂" or Escaped Unicode String
emoji_size | String (Optional) | Pick one: "small" "medium" "large"
thread | Integer (Optional) | ID of chat thread
img | Integer (Optional) | ID of Image
message | String (Optional) | Your chat message
sticker | Integer (Optional) | ID of sticker
user | Integer | ID of user
video | Integer (Optional) | ID of video
kick | Integer (Optional) | ID of user you want to kick out of a chat thread

* If you want to send message to chat thread, use object "thread" instead of "user".