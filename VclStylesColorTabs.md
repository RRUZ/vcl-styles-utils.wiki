The <a href='https://github.com/RRUZ/vcl-styles-utils/blob/master/Common/Vcl.Styles.ColorTabs.pas'>Vcl.Styles.ColorTabs</a> unit includes a new style hook for the TTabSheet component.

![https://dl.dropboxusercontent.com/u/12733424/Blog/VCl%20Utils/colortabsvclstyles2.png](https://dl.dropboxusercontent.com/u/12733424/Blog/VCl%20Utils/colortabsvclstyles2.png)

To use this style hook you must include the Vcl.Styles.ColorTabs unit in your uses class after of the Vcl.ComCtrls unit and then register the hook in this way.


```delphi
  TCustomStyleEngine.RegisterStyleHook(TCustomTabControl, TTabColorControlStyleHook);
  TCustomStyleEngine.RegisterStyleHook(TTabControl, TTabColorControlStyleHook);
```

Check a sample application [here](https://github.com/RRUZ/vcl-styles-utils/tree/master/Vcl%20Styles%20Color%20Tabs%20(Demo%20App))