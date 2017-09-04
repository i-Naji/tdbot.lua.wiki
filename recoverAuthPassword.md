Recovers password with recovery code sent to email. Works only when getAuthState returns authStateWaitPassword. Returns authStateOk on success
```lua
recoverAuthPassword(recovery_code)
```
Option | Description
--- | ---
`recovery_code` | Recovery code to check