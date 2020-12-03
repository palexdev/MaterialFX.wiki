### MFXScrollPane

* Styleclass: mfx-scroll-pane
* Stylesheets: mfx-scrollpane.css

### Styleable Properties
| Property        | Description                                                   | Type  | CSS Declaration | Values (specified only for CSS) |
|-----------------|---------------------------------------------------------------|-------|-----------------|---------------------------------|
| trackColor      | Specifies the color of the scroll bars track                  | Paint |                 |                                 |
| thumbColor      | Specifies the color of the scroll bars thumb                  | Paint |                 |                                 |
| thumbHoverColor | Specifies the color of the scroll bars thumb when mouse hover | Paint |                 |                                 |

Those customizations are achieved using CSS lookup colors

&nbsp;

### Utils
The class provides static methods to add smooth scrolling to the given scroll pane. This works best for "big" panes, for example it doesn't work very well with MFXNotifications because the content pane size is small and it scrolls too much.
Also, currently there's a bug, if you add smooth scrolling for both vertical and horizontal bars when scrolling both bars move.