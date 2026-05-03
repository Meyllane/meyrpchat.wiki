Channels are the central element of the plugin. They are the structures that decides the way the message needs to be formatted and how they have to broadcast the message to the server. 

# Types

Currently, there is 4 different types of channels:

- Ranged: A Ranged Channel is a Channel that will ask for a Range to be given to it to have additional information on how the message needs to be broadcasted. 
- Targeted: A Targeted Channel will ask for a specific player's name to broadcast the linked message exclusively to them. This can be used as a /tell alternative. 
- World: A World Channel will broadcast the linked message to the whole world (i.e. map).
- Server: A Server Channel will broadcast the linked message to the whole server, regardless of distance or world.

# Channel configuration

A Channel is always defined as follows:

```yaml
channel:
  - prefix: ""
    type: "ranged"
    format: "├├ <displayname/> [<descriptor>] <rangecolor><message/></rangecolor>"
    options:
        sendPermission: "meyrpchat.channel.send.basic"
        receivePermission: "meyrpchat.channel.receive.basic"
        castOnReceive: true
        castOnReceiveRange: 3
```

- `prefix`: The non-alphanumeric prefix that will trigger the channel. It can be left empty to have an equivalent of a "default" channel. **Each prefix has to be unique**. 