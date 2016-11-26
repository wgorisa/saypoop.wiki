```js
{
  "tags": {
    "tag1": 100, // count of poops in the tag
    "tag2": 123,
    ...
  },
  "userdata": {
    "$userId": {
      "poops": {
        "$poopId": true,
        "$poopId": true
      },
      "followingTags": {
        "tag1": true,
        "tag2": true
      }
    }
  },
  "poops": {
    "$poopId": {
      "text": "content of poop",
      "tags": {
        "tag1": true,
        "tag2": true
      },
      "posted_at": Date
    },
    "$poopId": {},
    ...
  },
  "notifications": {
    "$poopId": {
      "scream": 10, // count of reactions
      "innocent": 5
    }
  },
  "bestPoops": {
    "scream": {
      "$poopId": 10,
      "$poopId": 7,
      ...
    },
    "innocent": {
      "$poopId": 5,
      "$poopId": 9,
      ...
    }
  }
}
```