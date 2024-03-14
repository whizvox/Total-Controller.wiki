# Overview

A "controller profile" is essentially a configuration of textures that are conditionally drawn depending on the state of the controller. Ideally, the goal of a controller profile is to create an intuitive visualization of a controller's real-time inputs to be captured and used by some other video recording program. When starting the application, it will load pre-packaged "default" profiles, which are prepended with `[Default]`. It will also try to load any profiles present in the `profiles` folder, located wherever the JAR file is installed. In the select profile screen, you can press `O` to open this folder in your system's file browser. *TODO: Add functionality to copy an internal profile*

Profiles are JSON files that define 3 properties: `name`, `background`, and `inputs`. Here's an example outline:

    {
      "name": "Profile name here",
      "background": <see below>,
      "inputs": <see below>
    }

*For all properties listed below, unless a property is marked as **Required**, it is optional and will not cause an error if not defined.*

## `name`

Type: `string`, **Required**

Can be whatever string you want. This will be displayed in the select profile screen, and does not need to correspond with the file name at all.

## `background`

Type: *`Component`* (see below)

Defines the background image to be displayed. If not defined, nothing will be displayed.

## `inputs`

Type: *`Typed Component`* (see below) list

A list of components to be displayed as controller inputs.

# Components

A `component` is an object that has a few properties:

## `x` and `y`

Type: `int`, Default: `0`

The position of the component on the screen. The center of the screen corresponds to (0, 0), so if nothing is specified, this component will be rendered in the center of the screen.

## `texture`

Type: `string`

*TODO: Create a page about textures*

Represents a path to a PNG file located either in the local filesystem in the `theme` folder, or in the JAR file in the `theme` folder. [Click here](https://github.com/whizvox/Total-Controller/tree/main/assets/theme) to see all the available pre-packaged textures. Local filesystem takes higher priority. For example, if the value of this property is `xbox/a-button`, the application will attempt to load a texture located at `theme/xbox/a-button.png`. If not specified, then no texture will be drawn.

## `size`

Type: `float`, Default: `1.0`

Allow for resizing of the specified texture. This value will be interpreted as a multiplier of the texture's width and height. So a value of `2.5` will upscale the texture to 2.5 times its original size.

## `tint`

Type: `string`, Default: `"#ffffffff"` (white)

A tint applied to the texture when rendering. A color of pure white effectively means no tint will be applied. This is an RGBA-encoded hex value starting with a hash symbol (`#`). So a value of `"#ff0000ff"` is pure red, `"#000000ff"` is pure black, `"#898989ff"` is gray, etc.

## `width`

Type: `float`

An alternate way to set the component's size. The component will be resized so its width matches this property's value. So if an image is 200x300 px and this property is set to 300, the size will be set to `1.5` and the texture will be rendered at 300x450 px.

## `height`

Type: `float`

An alternate way to set the component's size. The component will be resized so its height matches this property's value. So if an image is 200x300 px and this property is set to 150, the size will be set to `0.5` and the texture will be rendered at 100x150 px.

# Typed Components

A `typed component` is like a plain component, but with extra properties depending on the type. This type is specified as part of the same object. So for example, this would be a `button` component:

    {
      "type": "button",
      "x": 40,
      "y": 50,
      "texture": "xbox/a-button",
      // more properties here
    }

As you can see, the type is specified via a `type` property that exists in the same object as every other property. All the available types and their additional properties are listed below.

## Button

Type: `button`

A simple digital button. It can exist in 2 possible states: pressed, or not pressed.

### `button`

Type: `int`, Default: `-1`

*TODO: Add functionality and page for detecting buttons*

A code which corresponds to a button on the controller.

### `overlay`

Type: `string`, Default: `<texture>`

Represents a path to a texture (see the `texture` property above). This overlay is rendered if the button is pressed, and is not rendered otherwise.

### `overlay_tint`

Type: `string`, Default: `"#ff0000ff"` (red)

A color tint to apply to the overlay texture.

### `replace`

Type: `boolean`, Default: `false`

Setting this to `true` will not render the underlying texture if the overlay is to be drawn, effectively "replacing" it.

## Analog Stick

Type: `analog_stick`

Also known as a joystick. Can be moved around in a circular area, and can also be pressed down on.

### `stick_overlay`

Type: `string`

A path to a texture which will be drawn with an offset depending on where the stick is pointing.

### `stick_tint`

Type: `string`, Default: `"#ffffffff"` (white)

A tint to be applied to the `stick_overlay` texture.

### `x_axis`

Type: `int`, Default: `-1`

A code which refers to the X axis of the analog stick.

### `y_axis`

Type: `int`, Default: `-1`

A code which refers to the Y axis of the analog stick.

### `invert_x_axis`

Type: `boolean`, Default: `false`

If `false`, an axis value of -1 will result in the `stick_overlay` texture being drawn offset left, and 1 will offset it to the right. If `true`, this is flipped.

### `invert_y_axis`

Type: `boolean`, Default: `true`

If `false`, an axis value of -1 will result in the `stick_overlay` texture being drawn offset down, and 1 will offset it up. If `true`, this is flipped.

### `button`

Type: `int`, Default: `-1`

A code which refers to a button on the controller. This should be the button associated with pressing down on the analog stick.

### `button_overlay`

Type: `string`, Default: `<texture>`

A path to a texture which will be drawn if a button associated with the analog stick is pressed.

### `button_tint`

Type: `string`, Default: `"#ff0000ff"` (red)

A tint to be applied to the `button_overlay` texture.

## Hitpad (buttons)

Type: `hitpad_buttons`

Also known as a D-Pad. Uses buttons instead of axes to specify which directions are pressed.

### `up_overlay`, `down_overlay`, `left_overlay`, and `right_overlay`

Type: `string`

A path to a texture to be overlaid on top of the parent texture if the corresponding direction is pressed.

### `up_button`, `down_button`, `left_button`, and `right_button`

Type: `int`, Default: `-1`

A code which refers to a button of the associated direction.

## Analog Button

Type: `analog_button`

An button which features a non-binary range of possible values. Examples of these would be the left and right triggers on a DualShock 4 (PlayStation 4) controller, or the L and R buttons on a Gamecube controller.

### `overlay`

Type: `string`, Default: `<texture>`

A texture to be partially rendered depending on far the button is pressed and the specified `direction` property.

### `overlay_tint`

Type: `string`, Default: `"#ff0000ff"` (red)

A tint to be applied to the `overlay` texture.

### `direction`

Type: `string`

The direction in which to render the `overlay` texture as the button is depressed further. This can be one of 5 possible values:

- `+x`: from left to right
- `-x`: from right to left
- `+y`: from bottom to top
- `-y`: from top to bottom
- `z`: from fully transparent to fully opaque

### `axis`

Type: `int`, Default: `-1`

A code which refers to the axis associated with this button.

### `min_value`

Type: `float`, Default: `0.0`

The minimum value the axis can read out.

### `max_value`

Type: `float`, Default: `1.0`

The maximum value the axis can read out.