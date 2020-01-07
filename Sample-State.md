```javascript
{
  "entities": {
    "subCattits": {
      "1": {
        "id": 1,
        "name": "trees".
        "description": "FOR DISCUSSION OF ACTUAL TREES",
        "moderator_id": [1],
        "subscriber_ids": [4, 17, 8],
        "num_subscribers": 3
      }
    },
    "comments": {
      "1": {
        "id": 1,
        "author_id": 2,
        "post_id": 1,
        "body": "you're on the wrong subCattit. this one is for talking about literal trees",
        "upvotes": 15
      },
      "2": {
        "id": 2,
        "parent_id": 1,
        "author_id": 3,
        "post_id": 1,
        "body": "like tree law!",
        "upvotes": -1
      }
    },
    "posts": {
      "1": {
        "post_id": 1,
        "author_id": 3,
        "title": "How to use catnip?",
        "body": "Idk guys I'm new I'm really clueless, help meowt here",
        "upvotes": 3
      }
    },
    "users": {
      "2": {
        "id": 3,
        "username": "tenderloin420",
        "email": "iamaCat@meow.io",
        "subscribed_cattits": [
          1,
          3
        ],
        "subscribed_users": [
          2,
          5,
          7
        ]
      }
    }
  }
}
```