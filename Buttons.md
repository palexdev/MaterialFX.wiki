### MFXButtons

* Styleclass: mfx-button
* Stylesheets: mfx-button.css

### Properties
| Property          | Description                                       |
|-------------------|---------------------------------------------------|
| rippleColor       | Specifies the ripples color on click              |
| rippleRadius      | Specifies the ripples radius on click             |
| rippleInDuration  | Specifies the start animation duration of ripples |
| rippleOutDuration | specifies the out anmation duration of ripples    |

### Styleable Properties
| Property   | Description                                      | Type       | CSS Declaration  | Values (specified only for CSS)       |
|------------|--------------------------------------------------|------------|------------------|---------------------------------------|
| depthLevel | Specifies the shadow strength around the button  | Enumerator | -mfx-depth-level | Level0 to Level5 (not case-sensitive) |
| buttonType | Specifies how the button appears, flat or raised | Enumerator | -mfx-button-type | FLAT, RAISED (not case-sensitive)     |

&nbsp;

You can also customize the RippleGenerator using CSS with the selector .ripple-generator, more info here [Ripple Generator](https://github.com/palexdev/MaterialFX/wiki/Home/RippleGenerator)