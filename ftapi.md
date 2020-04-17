## events
### events.on("newChat")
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
### events.on("usersChanged")
fires every time the userlist changes. callback returns entire userlist.
```
// example users list data
{
  FPSkbyoRxdMBpijIuYtFZrDAK852: {
                                  mod: true,
                                  selectedList: "-Lw_MjdU6bI9S4d6cL2O",
                                  status: true,
                                  username: "Andrew"
                                },
  LsEw02rY37dqP9lnCdLUsJuns9U2: {
                                  mod: true,
                                  selectedList: "0",
                                  status: true,
                                  supermod: true,
                                  username: "matt"
                                },
  OiJ7rcoNaNdvk3KlFGUJx1Fqjer2: {
                                  hostbot: true,
                                  mod: true,
                                  selectedList: "-LzYbBQbEZ1f5G4TKLWX",
                                  status: true,
                                  username: "jarvis"
                                 }
}
```