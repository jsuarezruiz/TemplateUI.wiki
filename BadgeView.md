## BadgeView

**Badges** are used to notify users of notifications or the status of something.

### Features

* Customize the position of the badge around the badge content.
* Use any kind of content.
* Customize the badge background, border or font size.
* Use animations for the badge text.
* ControlTemplate support.

### Using the control

Create an instance for the badge view control, set the **Text** property and the **Content** property.
```
<controls:BadgeView
    BackgroundColor="Red"
    TextColor="White"
    Text="1">
    <Label
        Text="BadgeView"/>
</controls:BadgeView>
```