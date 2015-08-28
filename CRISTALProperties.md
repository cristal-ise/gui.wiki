| Property | Description | Value |
|----------|-------------|---------------|
| OutcomeHandler.&lt;schema&gt;(.&lt;version&gt;) | Specify an implementation of OutcomeHandler to use for rendering and editing Outcomes of the given Schema, and optionally for a specific version of that Schema | Class name |
| EnableItemErase | Show the 'Erase' button on the Item properties pane, which called the PredefinedStep 'Erase' to remove the Item and all its data. | Boolean |
| DomainKeyListeners | Implementations of DomainKeyListener, which can push Item names to the GUI e.g. a barcode scanner | Comma-separated class names |
| Executors | Alternative job execution managers e.g. for batch execution | Comma-separated class names |
| WfPropertyPanel | Override the Activity property display panel | Class name |
| Console.bufferSize | Number of lines to keep in the console | Integer, default 200 |
| AppIcon | Uses as the window icon | Image URL |
| Logo | Image to display on the login and about dialogs | Image URL |
| Name | Centre name, displayed in the window title | MyCentre |
| GUI.Console.Port | Local port to listen for console connections | 8080 |
