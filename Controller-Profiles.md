# Overview

A "controller profile" is essentially a configuration of textures that are conditionally drawn depending on the state of the controller. Ideally, the goal of a controller profile is to create an intuitive visualization of a controller's real-time inputs to be captured and used by some other video recording program. When starting the application, it will load pre-packaged "default" profiles, which are prepended with `[Default]`. It will also try to load any profiles present in the `profiles` folder, located wherever the JAR file is installed. In the select profile screen, you can press `O` to open this folder in your system's file browser. *TODO: Add functionality to copy an internal profile*

Profiles are JSON files that define 3 properties: `name`, `background`, and `inputs`. Here's an example outline:

    {
      "name": "Profile name here",
      "background": <see below>,
      "inputs": <see below>
    }

## `name`

Type: `string`

Can be whatever string you want. This will be displayed in the select profile screen, and does not need to correspond with the file name at all.

## `background`

Type: *`Component`* (see below), **Optional**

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

Type: `string`, **Optional**

*TODO: Create a page about textures*

Represents a path to a PNG file located either in the local filesystem in the `theme` folder, or in the JAR file in the `theme` folder. [Click here](https://github.com/whizvox/Total-Controller/tree/main/assets/theme) to see all the available pre-packaged textures. Local filesystem takes higher priority. For example, if the value of this property is `xbox/a-button`, the application will attempt to load a texture located at `theme/xbox/a-button.png`. If not specified, then no texture will be drawn.

## `size`

Type: `float`, Default: `1.0`

Allow for resizing of the specified texture. This value will be interpreted as a multiplier of the texture's width and height. So a value of `2.5` will upscale the texture to 2.5 times its original size.

## `tint`

Type: `string`, Default: `"#ffffffff"` (white)

A tint applied to the texture when rendering. A color of pure white effectively means no tint will be applied. This is an RGBA-encoded hex value starting with a hash symbol (`#`). So a value of `"#ff0000ff"` is pure red, `"#000000ff"` is pure black, `"#898989ff"` is gray, etc.

## `width`

Type: `float`, **Optional**

An alternate way to set the component's size. The component will be resized so its width matches this property's value. So if an image is 200x300 px and this property is set to 300, the size will be set to `1.5` and the texture will be rendered at 300x450 px.

## `height`

Type: `float`, **Optional**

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

## `button`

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

*TODO: Add more after this*