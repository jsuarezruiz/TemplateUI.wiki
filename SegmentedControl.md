## SegmentedControl

Provides a simple way to choose and option from a linear set of two or more segments.

### Features

* Supports displaying the segments with text, font icons, or both.
* Different options to populate the control.
* Supports customizing text and other UI elements in an easy way.
* ControlTemplate support.

### Populate 

```
<controls:SegmentedControl
	BackgroundColor="Black"
	BackgroundColorSelected="DarkGray"
	TextColor="LightGray"
	TextColorSelected="White">
	<controls:SegmentedControl.ItemsSource>
		<x:Array Type="{x:Type x:String}">
			<x:String>Item 1</x:String>
			<x:String>Item 2</x:String>
			<x:String>Item 3</x:String>
			<x:String>Item 4</x:String>
		</x:Array>
	</controls:SegmentedControl.ItemsSource>
</controls:SegmentedControl>
```

```
<controls:SegmentedControl
	HeightRequest="50"
	CornerRadius="12"
	BackgroundColor="DarkViolet"
	BackgroundColorSelected="Violet"
	TextColor="LightGray"
	TextColorSelected="White">
	<controls:SegmentedItem
		Text="Item 1"
		Icon="rate.png"/>
	<controls:SegmentedItem
		Text="Item 2"
		Icon="shield.png"/>
	<controls:SegmentedItem
		Text="Item 3"
		Icon="tag.png"/>
</controls:SegmentedControl>
```

### Customization

```
<controls:SegmentedControl
	HasShadow="True">
</controls:SegmentedControl>
```

```
<controls:SegmentedControl
	CornerRadius="12">
</controls:SegmentedControl> 
```

```
<controls:SegmentedControl
	BackgroundColorSelected="Green"
	TextColorSelected="White"
	FontSizeSelected="12"
	FontAttributesSelected="Bold">
</controls:SegmentedControl>
```
### SelectedItem

### Events