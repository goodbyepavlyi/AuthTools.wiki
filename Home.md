# AuthTools <img src="https://github.com/pavlyi1/AuthTools/raw/main/images/pluginLogo-32.png"></img>

### What's AuthTools?
* AuthTools is an plugin for your server that can be a standalone plugin, hook for a AuthMe and nLogin or just do actions with the API.

### How does AuthTools work?
#### Standalone plugin
* When player joins the plugin immediately checks if player is already registered or not, if the player is registered the player has to log in.

#### Hooked
* When the plugin is hooked into nLogin or AuthMe the plugin will listen for events when the players logs in, if the player is registered with 2FA then the player will have to log in.

#### API
* When the plugin is listening only for APIs actions you have to control actions in your plugin that you wanna use API in.

### How does AuthTools communicate with AuthToolsBungee?
* Via plugin messages. When player logs in or registers AuthTools sends a plugin message to AuthToolsBungee and allows the player to use commands and server switching again.

## Navigation Pane
* [Home](https://github.com/pavlyi1/AuthTools/wiki/Home)
* Plugin
    * [Releases](https://github.com/pavlyi1/AuthTools/releases)
    * [Configuration](https://github.com/pavlyi1/AuthTools/wiki/Configuration)
    * [Messages](https://github.com/pavlyi1/AuthTools/wiki/Messages)
    * [Registration](https://github.com/pavlyi1/AuthTools/wiki/Registration)
* For Developers
    * [Hooking into AuthTools](https://github.com/pavlyi1/AuthTools/wiki/Hooking-into-AuthTools)
