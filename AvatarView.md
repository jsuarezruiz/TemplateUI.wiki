## AvatarView

The `AvatarView` control provides a graphical representation o user image.

### Features

* Supports for adding image and initials.
* Customizes the size, BorderColor, BackgroundColor, etc.
* Support different shapes.
* ControlTemplate support.

### Using the control

When using `AvatarView` without an image, you need to set the initials strings using the following properties:
* **AvatarName**
* **AvatarSurName**

`<controls:AvatarView AvatarName="Javier" AvatarSurName="Suarez" BorderColor="Black" BackgroundColor="Red"/>`

You can add a custom user image by setting the **ImageSource** property.

`<controls:AvatarView ImageSource="javier.jpg" BorderColor="Black" BackgroundColor="Red"/>`

### Shapes

The `AvatarView` control supports customization using the following built-in shapes using the **AvatarShape** property:

* Circle
* Square

In both cases a predefined size can be used using the **AvatarSize** property:

* ExtraSmall
* Small
* Medium
* Large
* ExtraLarge