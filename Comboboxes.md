

### MFXComboBoxes

* Styleclass: mfx-combo-box
* Stylesheet: mfx-combobox-style1.css (default, can switch)

### Properties
| Property       | Description                                           | Type       | CSS Declaration | Values (specified only for CSS)                 |
|----------------|-------------------------------------------------------|------------|-----------------|-------------------------------------------------|
| maxPopupWidth  | Specifies the max popup width, set to -1 to autosize  | Double     |                 |                                                 |
| maxPopupHeight | Specifies the max popup height, set to -1 to autosize | Double     |                 |                                                 |
| popupXOffset   | Specifies the x offset                                | Double     |                 |                                                 |
| popupYOffset   | Specifies the y offset                                | Double     |                 |                                                 |
| comboStyle     | Specifies the style of the combo box                  | Enumerator | -mfx-style      | Any value specified in the ComboBoxStyles class |


&nbsp;
&nbsp;


### MFXLegacyComboBoxes

* Styleclass: mfx-legacy-combo-box
* Stylesheet: mfx-combobox.css (legacy subfolder)

### Styleable Properties
| Property           | Description                                                             | Type    | CSS Declaration           | Values (specified only for CSS)          |
|--------------------|-------------------------------------------------------------------------|---------|---------------------------|------------------------------------------|
| lineColor          | Specifies the line's color when the control is focused                  | Paint   | -mfx-line-color           | Any CSS color, gradients should work too |
| unfocusedLineColor | Specifies the line's color when the control is not focused              | Paint   | -mfx-unfocused-line-color | Any CSS color, gradients should work too |
| lineStrokeWidth    | Specifies the lines' stroke width                                       | Double  | -mfx-line-stroke-width    | Any number                               |
| animateLines       | Specifies if the lines switch between focus/un-focus should be animated | Boolean | -mfx-animate-lines        | true or false                            |
| isValidated        | Specifies if validation is required for the control                     | Boolean | -mfx-validate             | true or false                            |

&nbsp;

A little side note, if you are going to use validation I suggest taking a look at the validator documentation and source code.