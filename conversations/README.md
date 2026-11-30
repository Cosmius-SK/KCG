# Conversations

Store append-only session transcripts and session indexes here.

Suggested layout:

```
conversations/
  sessions/
    <session-id>/
      index.json
      transcript.jsonl
```

Each transcript entry must follow `schemas/message.schema.json`. Keep secrets and unnecessary personal data out of transcripts. Record input commit SHAs so a session can be reconstructed.
