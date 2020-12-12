### MFXRadioButtons

* Styleclass: mfx-radio-button
* Stylesheets: mfx-radiobutton.css

### Styleable Properties
| Property            | Description                                                          | Type    | CSS Declaration            | Values (specified only for CSS)                          |
|---------------------|----------------------------------------------------------------------|---------|----------------------------|----------------------------------------------------------|
| selectedColor       | Specifies the control color when it is selected                      | Paint   | -mfx-selected-color        | Any CSS color, gradients don't work                      |
| unSelectedColor     | Specifies the control color when it is not selected                  | Paint   | -mfx-unselected-color      | Any CSS color, gradients don't work                      |
| selectedTextColor   | Specifies the text color when the control is selected                | Paint   | -mfx-selected-text-color   | Any CSS color, gradients and opacity don't work for text |
| unSelectedTextColor | Specifies the text color when the control is not selected            | Paint   | -mfx-unselected-text-color | Any CSS color, gradients and opacity don't work for text |
| changeTextColor     | Specifies if the text changes color according to the selection state | Boolean | -mfx-change-text-color     | true or false                                            |

&nbsp;

You can also customize the RippleGenerator using CSS with the selector .ripple-generator, more info here [Ripple Generator](https://github.com/palexdev/MaterialFX/wiki/Home/RippleGenerator)