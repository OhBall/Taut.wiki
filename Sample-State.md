```json
{
  "entities": {
    "users": {
      "23": {
        "id": 23,
        "username": "'John Wick'",
        "img_url": "https://tinyurl.com/y8qkpv8t"
      },
      "35": {
        "id": 35,
        "username": "'Joseph Joestar'",
        "img_url": "https://tinyurl.com/ycmy358w"
      }
    },
    "subscriptions": {
      "channels": {
        "1": {
          "id": 1,
          "name": "#general",
          "messageIds": [
            5,
            8
          ]
        },
        "2": {
          "id": 2,
          "name": "#free-talk",
          "messageIds": [
            15,
            16
          ]
        }
      },
      "directMessages": {
        "2": {
          "id": 2,
          "usersIds": [
            23,
            35
          ],
          "messageIds": [
            55,
            56
          ]
        }
      }
    },
    "messages": {
      "5": {
        "id": 5,
        "body": "Your next line is: \"Anyone have a pencil?\"",
        "user_id": 35
      },
      "8": {
        "id": 8,
        "body": "Anyone have a pencil?",
        "user_id": 23
      },
      "15": {
        "id": 15,
        "body": "Where's my dog?",
        "user_id": 23
      },
      "16": {
        "id": 16,
        "body": "I don't know, but Ziggy is right here.",
        "user_id": 35
      }
    }
  },
  "ui": {
    "selectedConversationID": 4,
    "selectedConversationType": "Channel/DM_Conversation",
    "loading": "true/false"
  },
  "errors": {
    "login": [
      "Incorrect username/password combination"
    ],
    "permissions": [
      "You don't have permission to join this channel"
    ]
  },
  "session": {
    "currentUserID": 23
  }
}
```