### MFXCheckboxes

* Styleclass: mfx-checkbox
* Stylesheets: mfx-checkbox.css

### Properties
| Property       | Description                                        | Type   | CSS Declaration      | Values (specified only for CSS)                  |   |   |
|----------------|----------------------------------------------------|--------|----------------------|--------------------------------------------------|---|---|
| checkedColor   | Specifies the color of the box when it's checked   | Paint  | -mfx-checked-color   | Any CSS color, gradients should work too         |   |   |
| uncheckedColor | Specifies the color of the box when it's unchecked | Paint  | -mfx-unchecked-color | Any CSS color, gradients should work too         |   |   |
| markType       | Specifies the shape of the mark                    | String | -mfx-mark-type       | Valid values are found in the FontResources enum |   |   |
| markSize       | Specifies the size of the mark                     | Double | -mfx-mark-size       | Any number                                       |   |   |
&nbsp;

You can also customize the RippleGenerator using CSS with the selector .ripple-generator, more info here [Ripple Generator](https://github.com/palexdev/MaterialFX/wiki/Home/RippleGenerator)