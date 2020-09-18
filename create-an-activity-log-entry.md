create some json in a file named `chgalg.json`:

```json
{ 
  "chgalg": {
    "description": "i fixed it...",
    "analyst": {
      "@COMMON_NAME": "Gaida, Oliver "
    },
    "change_id": {
      "@COMMON_NAME": "CO000001"
    },
    "type": {
      "@COMMON_NAME": "Log Comment"
    }
  }
}
```

an the create the `chgalg` record with rusdc:

```bash
cat chgalg.json | rusdc create
```