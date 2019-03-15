## Requests

### User Info
Requests user info and tweets for the "Guess the Tweet" game mode.

```json
{
  "request": "userinfo",
  "handle": ...
}
```

### Blank
Requests user info and processed tweets for the "Complete the Tweet" game mode.

```json
{
  "request": "blank",
  "handle": ...
}
```

## Responses

### User Info
User info and tweets, for the "Guess the Tweet" game mode.

```json
{
  "response": "userinfo",
  "user": {
    "handle": ...,
    "follower_count": ...,
    "tweet_count": ...,
    "profile_pic_url": ...,
    "recent_tweets": [
      {
        "body": ...,
        "timestamp": ...
      },
      {
        "body": ...,
        "timestamp": ...
      },
      ...
    ]
   }
}
```

### Blank
User info and processed tweets for the "Complete the Tweet" game mode.

```json
{
  "response": "blank",
  "handle": ...,
  "recent_tweets": [
    {
      "body": ...,
      "word": ...,
      "timestamp": ...,
      "possibilities": {
        "synonyms": [...],
        "antonyms": [...]
    },
    ...
  }
}
```

### Error
An error response with a human readable error, and a technical error.

```json
{
  "response": "error",
  "human_readable_error": ...,
  "error": ...
}
```