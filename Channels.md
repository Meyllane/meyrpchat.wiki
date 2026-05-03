Channels are the central element of the plugin. They are the structures that decides the way the message needs to be formatted and how they have to broadcast the message to the server. 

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
```

- `prefix`: The non-alphanumeric prefix that will trigger the channel. It can be left empty to have an equivalent of a "default" channel. **Each prefix has to be unique**. 
- `type`: The type of the channel, as described below. The allowed types are: ranged, targeted, world, server.
- `format`: A string that will be processed by the AdventureAPI TagBuilder. The Tags will be processed/replaced by the relevant element. AdventureAPI Tags should all work without problem. The plugin also provides the user with a variety of custom Tags to control the format of the messages. More information below.
- `options`: A set of options that can be passed to a specific Channel. If a Channel does not need any options, the field can be entirely omitted. More on that below.   

For example, the Channel showed above is a Ranged Channel with no prefix, meaning that it just asks for a Range prefix. When used, if the player as the specified permission, the message will be broadcasted with the following appearance:

<img width="1277" height="51" alt="image" src="https://github.com/user-attachments/assets/d80704e3-e623-4e83-a57a-a3689955dec9" />
 
This message will be displayed to players that are in the range defined by the Range and that have the specific permission.

## Types

Currently, there is 4 different types of channels:

- Ranged: A Ranged Channel is a Channel that will ask for a Range to be given to it to have additional information on how the message needs to be broadcasted. 
- Targeted: A Targeted Channel will ask for a specific player's name to broadcast the linked message exclusively to them. This can be used as a /tell alternative. 
- World: A World Channel will broadcast the linked message to the whole world (i.e. map).
- Server: A Server Channel will broadcast the linked message to the whole server, regardless of distance or world.

## Custom Tags

- `<descriptor/>`: If the Channel is a Ranged Channel, the `<descriptor/>` Tag will be replaced by the `descriptor` parameter of the used Ranged.
- `<displayname/>`: Will be replaced by the displayname (or the nickname) for the player sending the message. Hovering over the name will show a tooltip wit the player's displayname (useful in case the player as a nickname).
- `<message/>`: The message that the player wrote and that will be processed by the plugin. In the example showed at the top of the page, this would be equal to "This is a test message."
- `<rangecolor>`: If the Channel is a Ranged Channel, the tag will color the message using the `color` parameter of the range. To control the coloring correctly, be sure to open and close the Tag as such: <rangecolor> ... </rangecolor>. In the example above, this is how we manage to color the `<message/>` according to the Range's color.
- `<rangeprefix/>`: If the Channel is a Ranged Channel, allows to display the prefix of the Range. 
- `<target/>`: If the Channel is a Targeted Channel, allows to replace the Tag by display name (or the nickname) for the target. It's basically a `<displayname/>` but for the target of a Targeted Channel.

## Channel Options

A Channel can take options to further tune its behavior. The allowed options are: 

- `sendPermission`: If you need the Channel to first check if the player has the permission to use the Channel. The specified permission will be read by the plugin and registered at load time. 
- `receivePermission`: If you need the Channel to first check if the player has the permission to see the Channel. The specified permission will be read by the plugin and registered at load time.
- `castOnReceive`: Useful for Targeted Channels. Indicated if the message has to broadcasted around the player when received, if you want to create a sort of talkie-walkie Channel.
- `castOnReceiveRange`: Goes with the previous option. Indicates the range of the broadcasted message.     