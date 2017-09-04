Checks password for correctness
```lua
checkAuthPassword(password)
```
Works only when `getAuthState` returns `authStateWaitPassword`. Returns `authStateOk` on success

Option | Description
--- | ---
`password` | Password to check