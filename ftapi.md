# getting started
### ftapi.init()

# events
### ftapi.events.on("newChat")
fires for every new chat message. callback returns data on the new chat message
```
// example chat data
{
  id: "LsEw02rY37dqP9lnCdLUsJuns9U2",
  name: "matt",
  time: 1587142349431,
  txt: "mr wavehair keepin you quiet",
  chatid: "-M582_7ryxq3bMD0oorx"
}
```
### ftapi.events.on("usersChanged")
fires every time the userlist changes. callback returns entire userlist.
```
// example users list data
{
  FPSkbyoRxdMBpijIuYtFZrDAK852: {
                                  mod: true,
                                  username: "Andrew"
                                },
  LsEw02rY37dqP9lnCdLUsJuns9U2: {
                                  mod: true,
                                  supermod: true,
                                  username: "matt"
                                },
  OiJ7rcoNaNdvk3KlFGUJx1Fqjer2: {
                                  hostbot: true,
                                  mod: true,
                                  username: "jarvis"
                                 }
}
```