### MFXHLoader and MFXVLoader
Respectively, they extend HBox and VBox.  
The idea was to provide some easy/fast way to create a dashboard or a navbar which automatizes the views switching. I would say that the goal has been achieved, and they work quite well.  

A few notes:   
1. I recommend to not use too many of them, they **could** have a noticeable impact on performance since they use threads to load the FXML files without blocking the application.
2. I recommend wrapping them in a MFXScrollPane if there will be a lot of views/buttons, example in the demo.
3. (**Important**). Before calling any addItem method the contentPane on which views will be switched must be set.
4. (**Important**). When I test the library with the demo which uses MFXVLoader (happens with MFXHLoader too ofc) **sometimes** a NullPointerException is thrown, I suspect there's an issue with the threads loading system and the JavaFX Thread but the app seems to work anyway as if it is a 'false alarm'. If someone wants to give a look and fix the issue, it would be greatly appreciated, feel free to send a PR or contact me.  

As you can see in the demo, sometimes JavaFX controllers need external references, to achieve this both the loaders provide a method which accepts a controller class to set the controller factory. To be honest I didn't know what they were, how to use them, I used to initialize the controllers with a specific method passing the references I needed, but now I know how to use them and I must say they can be quite useful if you don't want to use a DI framework.