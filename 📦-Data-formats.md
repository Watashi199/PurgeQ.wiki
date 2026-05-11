# Import / Export

PurgeQ supports JSON and CSV formats.

# JSON Format

## Simple

```json
{
  "items": ["User1", "User2"]
}
```

## Full

```json
{
  "items": [
    {
      "faceit_name": "User1",
      "reason": "Cheating",
      "author": "Admin"
    }
  ],
  "default_author": "Admin"
}
```
# CSV Format

```csv
faceit_name,reason,author
User1,Cheating,Admin
User2,Toxic,Admin
```

## Headers:

* faceit_name (required)
* reason (optional)
* author (optional)