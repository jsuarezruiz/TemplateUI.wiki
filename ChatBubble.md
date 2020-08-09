## ChatBubble

The **ChatBubble** control provides an easy way to create conversational chat experience.

### Features
* Support for any message content.
* Different bubble types.
* Allow to customize the bubble text font.
* ControlTemplate support.

### Using the control

Create a new ChatBubble and set the **Text** and **BackgroundColor**:
```
<controls:ChatBubble
    BubbleType="Receiver"
    BackgroundColor="LightSeaGreen"
    TextColor="White"
    Text="Lorem ipsum dolor sit amet"/>
```

### Different Bubble Types

The **BubbleType** property helps differentiate between the sender and receiver of the messages.

```
<controls:ChatBubble
    BubbleType="Receiver"
    BackgroundColor="LightSeaGreen"
    TextColor="White"
    Text="Lorem ipsum dolor sit amet"/>

<controls:ChatBubble
    BubbleType="Sender"
    BackgroundColor="DarkKhaki"
    TextColor="White"
    Text="Lorem ipsum dolor"/>
```

### Customize the message

### Use custom content