### MFXListViews

* Styleclass: mfx-list-view
* Stylesheets: mfx-listview.css
* Cell factory: MFXListCell

### Properties
| Property        | Description                                                   | Type     | CSS Declaration | Values (specified only for CSS) |
|-----------------|---------------------------------------------------------------|----------|-----------------|---------------------------------|
| trackColor      | Specifies the color of the scrollbars' track                  | Paint    |                 |                                 |
| thumbColor      | Specifies the color of the scrollbars' thumb                  | Paint    |                 |                                 |
| thumbHoverColor | Specifies the color of the scrollbars' thumb when mouse hover | Paint    |                 |                                 |
| hideAfter       | Specifies the time after which the scrollbars are hidden.     | Duration |                 |                                 |

### Styleable Properties
| Property       | Description                                                                    | Type       | CSS Declaration      | Values (specified only for CSS)       |
|----------------|--------------------------------------------------------------------------------|------------|----------------------|---------------------------------------|
| hideScrollBars | Specifies if the scrollbars should be hidden when the mouse is not on the list | Boolean    | -mfx-hide-scrollbars | true or false                         |
| depthLevel     | Specifies the shadow strength around the control                               | DepthLevel | -mfx-depth-level     | Level0 to Level5 (not case-sensitive) |

&nbsp;

Further customization is possible using selectors for cells and ripple generator: '.mfx-list-cell' and '.ripple-generator'
