### MFXDialogs

* Styleclass: mfx-dialog
* Stylesheets: mfx-dialog.css

### Properties from base class AbstractMFXDialog
| Property        | Description                                                                                                                                                          |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| title           | This property is used to bind Label text property to the dialog one so when the title is changed with the dialog's setter the label text is automatically updated    |
| content         | This property is used to bind Label text property to the dialog one so when the content is changed with the dialog's setter the label text is automatically updated. |
| scrimBackground | Specifies if on shown the dialog's parent should be scrimmed                                                                                                         |
| scrimOpacity    | Specifies the strength of the scrim effect                                                                                                                           |
| overlayClose    | Specifies if the dialog should close when clicking on the dialog's parent                                                                                            |
| isDraggable     | Specifies if the dialog should be draggable in its parent                                                                                                            |
| animateIn       | Specifies if dialog show should be animated                                                                                                                          |
| animateOut      | Specifies if the dialog close should be animated                                                                                                                     |
| animationMillis | Specifies the duration of the animations                                                                                                                             |

In the demo I created a new dialog in SceneBuilder, the info dialog. Since they can be built in SceneBuilder they should be enough versatile.  
If you build a new dialog in SceneBuilder and you have a title and a content, don't forget to bind them to the dialog properties, like it's done in the class MFXDialogFactory