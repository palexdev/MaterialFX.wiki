### MFXToggleButtons

* Styleclass: mfx-toggle-button
* Stylesheets: mfx-togglebutton.css

### Styleable Properties
| Property          | Description                                                                  | Type   | CSS Declaration          | Values (specified only for CSS)          |
|-------------------|------------------------------------------------------------------------------|--------|--------------------------|------------------------------------------|
| toggleColor       | Specifies the color of the circle when toggled                               | Paint  | -mfx-toggle-color        | Any CSS color, gradients should work too |
| unToggleColor     | Specifies the color of the circle when untoggled                             | Paint  | -mfx-untoggle-color      | Any CSS color, gradients should work too |
| toggleLineColor   | Specifies the color of the line when toggled                                 | Paint  | -mfx-toggle-line-color   | Any CSS color, gradients should work too |
| unToggleLineColor | Specifies the colot of the line when untoggled                               | Paint  | -mfx-untoggle-line-color | Any CSS color, gradients should work too |
| size              | Specifies the size of the toggle button, NOTE: optimal values from 8 upwards | Double | -mfx-size                | Any number                               |

&nbsp;

You can also customize the RippleGenerator using CSS with the selector .ripple-generator, more info here [Ripple Generator](https://github.com/palexdev/MaterialFX/wiki/Home/RippleGenerator)

&nbsp;

### MFXToggleNodes

* Styleclass: mfx-toggle-node
* Stylesheets: mfx-togglenode.css

### Styleable Properties
| Property        | Description                                                   | Type       | CSS Declaration       | Values (specified only for CSS)          |
|-----------------|---------------------------------------------------------------|------------|-----------------------|------------------------------------------|
| size            | Specifies the size of the toggle node (both width and height) | Double     | -mfx-size             | Any number                               |
| toggleShape     | Specifies the shape of the toggle node                        | Enumerator | -mfx-shape            | CIRCLE, RECTANGLE (not case-sensitive)   |
| selectedColor   | Specifies the background color when selected                  | Paint      | -mfx-selected-color   | Any CSS color, gradients should work too |
| unSelectedColor | Specifies the background color when not selected              | Paint      | -mfx-unselected-color | Any CSS color, gradients should work too |

&nbsp;

You can also customize the RippleGenerator using CSS with the selector .ripple-generator, more info here [Ripple Generator](https://github.com/palexdev/MaterialFX/wiki/Home/RippleGenerator)