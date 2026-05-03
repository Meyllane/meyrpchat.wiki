The plugin allows the player to link the currently held item in the message. This can be useful in case the player does not want to fully describe the item in a emote but still wants others to easily read the description. When the "replacement word" (defined below) is hovered over, the item's tooltip appears, just as it would if the player directly moused over the item in their inventory.

In the `config.yml`, the configuration is: 

```yaml
#The piece of text the plugin will check to replace by the item the player is currently holding in hand. You can put
#whatever non alphanumeric character that you want, but keep the "item" word sandwiched between the characters.
#Example :
# Good : [item] / &&item]]
# Bad: [] / &&]] / [i&
itemReplacementTag: "[item]"
```

Any non-alphanumeric character can be used here, but the word "item" as to be left as is. When the player will use this function, they will be able to change it by the corresponding word.

## Example of use

Let's assume that prefixing the message with `*` allows for the use of a Channel configured as follows:

```yaml
  - prefix: "*"
    type: "ranged"
    format: "►<displayname/> <italic><rangecolor><message></rangecolor></italic>"
```

If one has a renamed/relored item such as: 
<img width="1373" height="554" alt="image" src="https://github.com/user-attachments/assets/a6c2f0da-1d3b-480f-80e1-a4eb53872e6c" />

Then they can write the following emote while holding the item: 
<img width="777" height="63" alt="image" src="https://github.com/user-attachments/assets/c2eab223-b966-46fc-8b70-ed6a79896470" />

And after sending the message, this will be displayed as: 

<img width="2404" height="289" alt="image" src="https://github.com/user-attachments/assets/f34cf416-f99b-4644-b4e0-e7f44de35ff3" />
