Check bot's authentication token to log in as a bot
```lua
checkAuthBotToken(token)
```
Works only when `getAuthState` returns `authStateWaitPhoneNumber`. Can be used instead of `setAuthPhoneNumber` and `checkAuthCode` to log in. Returns `authStateOk` on success

Option | Description
--- | ---
`token` | Bot token