Here is a list of events to listen for with `bot.on("Event Name")`

**Note**: All events return a [Any] variable. This is a limitation of the actual language. Get the actual info by `let info = data[0] as! Type`

* **channelCreate** - Fired when a channel is created. Returns Channel (Guild) or DMChannel

    ```swift
    bot.on("channelCreate") { data in
      if let channel = data[0] as? DMChannel {
      }else {
        let dmChannel = data[0] as! Channel
      }
    ```
* **channelDelete** - Fired when a channel is deleted. Returns Channel (Guild) or DMChannel

    ```swift
    bot.on("channelDelete") { data in
      if let channel = data[0] as? DMChannel {
      }else {
        let dmChannel = data[0] as! Channel
      }
    ```
* **channelUpdate** - Fired when a channel is updated. Returns Channel (Guild) or DMChannel

    ```swift
    bot.on("channelUpdate") { data in
      if let channel = data[0] as? DMChannel {
      }else {
        let dmChannel = data[0] as! Channel
      }
    ```
* **guildBanAdd** - Fired when a member of a guild is banned. Returns GuildID (String) and User

    ```swift
    bot.on("guildBanAdd") { data in
      let guildId = data[0] as! String
      let user = data[1] as! User
    }
    ```
* **guildBanRemove** - Fired when a user is unbanned from a guild. Returns GuildID (String) and User

    ```swift
    bot.on("guildBanRemove") { data in
      let guildId = data[0] as! String
      let user = data[1] as! User
    }
    ```
* **guildAvailable** - Fired when a guild comes online from unavailable. Returns Guild

    ```swift
    bot.on("guildAvailable") { data in
      let guild = data[0] as! Guild
    }
    ```
* **guildCreate** - Fired when the bot connects to a new guild. Returns Guild

    ```swift
    bot.on("guildCreate") { data in
      let guild = data[0] as! Guild
    }
    ```
* **guildUnavailable** - Fired when a guild goes offline/unavailable to use by the bot. Returns UnavailableGuild

    ```swift
    bot.on("guildUnavailable") { data in
      let guild = data[0] as! UnavilableGuild
    }
    ```
* **guildDelete** - Fired when the bot gets kicked, or leaves a guild. Returns GuildID (String)

    ```swift
    bot.on("guildDelete") { data in
      let guildId = data[0] as! String
    }
    ```
* **guildEmojisUpdate** - Fired when a guild updates its custom emojis. Returns GuildID (String) and [Emoji]

    ```swift
    bot.on("guildEmojisUpdate") { data in
      let guildId = data[0] as! String
      let emojis = data[1] as! [Emoji]
    }
    ```
* **guildIntegrationsUpdate** - Fired when a guild updates its integrations. Returns GuildID (String)

    ```swift
    bot.on("guildIntegrationsUpdate") { data in
      let guildId = data[0] as! String
    }
    ```
* **guildMemberAdd** - Fired when a user joins a guild. Returns GuildID (String) and Member

    ```swift
    bot.on("guildMemberAdd") { data in
      let guildId = data[0] as! String
      let member  = data[1] as! Member
    }
    ```
* **guildMemberRemove** - Fired when a user leaves a guild. Returns GuildID (String) and User

    ```swift
    bot.on("guildMemberRemove") { data in
      let guildId = data[0] as! String
      let user = data[1] as! User
    }
    ```
* **guildMemberUpdate** - Fired when a member updates his guild settings (nickname, etc). Returns Member

    ```swift
    bot.on("guildMemberUpdate") { data in
      let member  = data[0] as! Member
    }
    ```
* **guildRoleCreate** - Fired when a guild role is created. Returns GuildID (String) and Role

    ```swift
    bot.on("guildRoleCreate") { data in
      let guildId = data[0] as! String
      let role = data[1] as! Role
    }
    ```
* **guildRoleDelete** - Fired when a guild role is deleted. Returns GuildID (String) and RoleID (String)

    ```swift
    bot.on("guildRoleDelete") { data in
      let guildId = data[0] as! String
      let roleId = data[1] as! String
    }
    ```
* **guildRoleUpdate** - Fired when a guild role is updated. Returns GuildID (String) and Role

    ```swift
    bot.on("guildRoleUpdate") { data in
      let guildId = data[0] as! String
      let role = data[0] as! Role
    }
    ```
* **guildUpdate** - Fired when a guild's settings are updated. Returns Guild

    ```swift
    bot.on("guildUpdate") { data in
      let guild = data[0] as! Guild
    }
    ```
* **messageCreate** - Fired when a message is created in either a DM or a guild channel. Returns Message

    ```swift
    bot.on("messageCreate") { data in
      let msg = data[0] as! Message
    }
    ```
* **messageDelete** - Fired when a message is deleted in either a DM or a guild channel. Returns MessageID (String) and ChannelID (String)

    ```swift
    bot.on("messageDelete") { data in
      let msgId = data[0] as! String
      let channelId = data[1] as! String
    }
    ```
* **messageUpdate** - Fired when someone updates their message either in a DM or a guild channel. Returns MessageID (String) and ChannelID (String)

    ```swift
    bot.on("messageUpdate") { data in
      let msgId = data[0] as! String
      let channelId = data[1] as! String
    }
    ```
* **presenceUpdate** - Fired when someone goes online, idle, etc. Returns UserID (String) and ["status": status, "game": ["name": name, "type": type, "url": url]]

    ```swift
    bot.on("presenceUpdate") { data in
      let userId = data[0] as! String
      let presence = data[1] as! [String: Any]
      //print(presence["status"])
    }
    ```
* **ready** - Fired when a shard is ready to accept events and requests. Returns User (for the bot)

    ```swift
    bot.on("ready") { data in
      let user = data[0] as! User
    }
    ```
* **typingStart** - Fired when someone in either a DM or a guild channel starts typing. Returns ChannelID (String), UserID (String), and Date (typing start timestamp)

    ```swift
    bot.on("typingStart") { data in
      let channelId = data[0] as! String
      let userId = data[1] as! String
      let timestamp = data[2] as! Date
    }
    ```
* **userUpdate** - Fired when a user updates their settings. Returns User

    ```swift
    bot.on("userUpdate") { data in
      let user = data[0] as! User
    }
    ```