Check bot's authentication token to log in as a bot. Works only when `getAuthState` returns `authStateWaitPhoneNumber`. Can be used instead of `setAuthPhoneNumber` and `checkAuthCode` to log in. Returns `authStateOk` on success
```lua
checkAuthBotToken(token)
```
Option | Description
--- | ---
`token` | Bot token