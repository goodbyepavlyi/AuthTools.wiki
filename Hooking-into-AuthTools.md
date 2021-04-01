# API
AuthTools offers an API for performing actions and controlling them.<br>
You can get `AuthToolsApi` class by importing `pavlyi.authtools.AuthToolsApi`.

#### Getting the classes
`getInstance()` - Gives u an whole access to the AuthTools (Main) class of the plugin.<br>
`getConfig()` - Gives u an access to the Config class.<br>
`getMessages()` - Gives u an whole access to the Messages class.<br>
`getMySQL()` - Gives u an whole access to the MySQL backend class.<br>
`getMongoDB()` - Gives u an whole access to the MongoDB backend class.<br>
`getYAMLConnection()` - Gives u an whole access to the YAML backend class.<br>
`getGoogleAuthenticator()` - Gives u an whole access to the GoogleAuthenticator class that is used.<br>
`getSpawnHandler()` - Gives u an whole access to the Spawn class where's the lobby and spawn set.<br>

#### Getting the Misc utilities.
`hasAnUpdate()` - Returns you a boolean status if the plugin needs an update.<br>
`isHooked()` - Returns you a boolean status if the plugin is hooked into nLogin, AuthMe or API.<br>
`getUser()` - Gives u an whole access to the Users class where you can set or get the settings of player.<br>
`isLogged()` - Returns you a boolean status if the player is logged in.<br>
`isRegistered()` - Returns you a boolean status if the player is registered.<br>
`setSpawn()` - Sets a spawn on the given location.<br>
`setLobby()` - Sets a lobby on the given location.<br>
`isLogged()` - Returns you a boolean status if the player is logged in.<br>
`isRegistered()` - Returns you a boolean status if the player is registered.<br>

#### Login & Register
`requireLogin()` - Makes player to login only if they do have 2FA enabled.<br>
`requireRegister()` - Makes player register only if they don't have 2FA enabled.<br>

# Events
`AuthToolsPlayerLoggedEvent` - This event calls when player log in.<br>
`AuthToolsPlayerRegisteredEvent` - This event calls when player registers.<br>
`AuthToolsPlayerRecovered2FAEvent` - This event calls when player recovers 2FA using `/2fa recover` command.
