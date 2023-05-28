Here's some things you need to know, when you're using RailDriver:

- You _do not_ need to parent RailDriver's E2 chip to _anything._ RailDriver takes care of this for you.
- You _do not_ need to do any wiring whatsoever. RailDriver has no physical I/O ports.
- OTA Updates is the preferred & recommended method to keep RailDriver up-to-date.
- RailDriver's E2 chip _will_ disappear from view, when you use it in a multiplayer server. This is a convenience measure, that provides peace-of-mind against would-be griefers. You can still edit the source code yourself & keep it updated.
- If you need to reboot/restart/reset RailDriver, type `.raildriver restart` into your chat.
- Restarting &/or updating RailDriver will _only_ work when your locomotive is not moving.
- You are controlling your locomotive's speed. RailDriver's control loop will maintain this speed, regardless of the track's conditions.