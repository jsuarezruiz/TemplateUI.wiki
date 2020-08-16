## Rate

Allows user to rate something by tapping on the icon that represents a rate.

### Features

* Can specify the rate items count.
* Allow to customize the rate icon.
* ControlTemplate support.

<img src="https://github.com/jsuarezruiz/TemplateUI/blob/master/images/templateui-rate.png" Width="250" />

### Using the control

`<controls:Rate />`

### Appearance

### Restrict the user interaction

The control provides support for changeable or unchangeable values. This is achieved by the **IsReadOnly** property.

```
<controls:Rate
    ItemCount="5"
    ItemSize="30"
    Value="3"
    IsReadOnly="True"/>
```