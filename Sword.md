This is the main (if not only) class in Sword that you will use.

```swift
import Sword

let bot = Sword(token: "")
```

For every function that returns an optional, nil if there was a problem in the request, or its actual type if successful. I would check before force unwrapping those ;)

Here is a list of functions that Sword can use.

* **add** - Add User to Guild. Completion: Member?

    ```swift
    bot.add(user: "userId here", to: "guildId here"/*, with: ["nick": "Nickname here"]*/) { data in
      if let member = data as? Member {
      }
    }
    ```