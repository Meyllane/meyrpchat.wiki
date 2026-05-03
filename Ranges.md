Ranges are on of the bases of the plugin. When a Channel of the Ranged category is called, it will always refer to the Ranges defined in this section of the `config.yml` file.

# Structure of a Range

A range is always defined as follow: 

```yaml
range:
  - prefix: "#"
    range: 3
    descriptor: "whispers"
    color: "#842bb0"
    default: false
```
- `prefix`: The non-alphanumeric prefix that will be used to indicate the range to be called. When using a Ranged Channel, the message needs to be prefixed by both the Channel's and the Range's symbol (the order is not important). For example, if their is a Ranged Channel defined with the symbol `**`, we would need to prefix the message with `**#` (or `#**`) to trigger the Ranged Channel and give it the range defined above. **Each prefix has to be unique**.
- `range`: Indicates the number of block the message will be able to travel. The "emission cube" created is centered around the player sending the message.
- `descriptor`: The descriptor is a small text that will be displayed if you use the `<descriptor/>` Tag in the Channel's format.
- `color`: The hexadecimal color that will be displayed if you use the `<rangecolor>` Tag in the Channel's format.
- `default`: A boolean that indicates if this range is the default range to be used if a Ranged Channel is invoked without a specific Range. Having more than one default Range will trigger an error in the plugin and make it only consider the first default Range.

# Examples

Below a couple of Ranges to serve as an example: 

```yaml
range:
  - prefix: "###"
    range: 3
    descriptor: "whispers"
    color: "#842bb0"
    default: false
  - prefix: "-"
    range: 10
    descriptor: "says quietly"
    color: "#2b6bb0"
    default: false
  - prefix: "" #This can be left empty
    range: 15
    descriptor: "says"
    color: "#83bb7c"
    default: true
```
