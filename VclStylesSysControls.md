The **Vcl.Styles.Utils** add support for styling for the [Common Windows dialogs](https://msdn.microsoft.com/en-us/library/windows/desktop/ms646954(v=vs.85).aspx) (Open/Save File, Find/Replace, Color, Page Setup, Print) which in Delphi are wrapped for the TOpenDialog, TSaveDialog and so on.  

Follow the next instructions to style the dialogs.

### Classic Dialogs ###

To activate this functionality the _UseLatestCommonDialogs_ global variable must be set to **false**.

Also you must include these units on the project.

  * Vcl.Styles.Utils.Menus        //Style Popup and Shell Menus (class #32768)
  * Vcl.Styles.Utils.Forms        //Style dilaogs box (class #32770)
  * Vcl.Styles.Utils.StdCtrls     //Style buttons, static, and so on
  * Vcl.Styles.Utils.ComCtrls     //Style SysTreeView32, SysListView32
  * Vcl.Styles.Utils.ScreenTips   //Style Screen 
  * Vcl.Styles.Utils.SysControls  
  * Vcl.Styles.Utils.SysStyleHook 

![https://theroadtodelphi.files.wordpress.com/2015/04/32.png](https://theroadtodelphi.files.wordpress.com/2015/04/32.png)

### Modern Dialogs ###

To activate this functionality the _UseLatestCommonDialogs_ global variable must be set to **true**.

Also you must include these units on the project.

  * Vcl.Styles.Hooks
  * Vcl.Styles.Utils.Menus        //Style Popup and Shell Menus (class #32768) 
  * Vcl.Styles.Utils.Forms        //Style dilaogs box (class #32770)
  * Vcl.Styles.Utils.StdCtrls     //Style buttons, static, and so on
  * Vcl.Styles.Utils.ComCtrls     //Style SysTreeView32, SysListView32
  * Vcl.Styles.Utils.ScreenTips   //Style Screen 
  * Vcl.Styles.Utils.SysControls  
  * Vcl.Styles.Utils.SysStyleHook 


![https://theroadtodelphi.files.wordpress.com/2015/07/vclstylesw10.png](https://theroadtodelphi.files.wordpress.com/2015/07/vclstylesw10.png)

### Related articles ###

* [The VCL Styles Utils Project now supports dialogs and popup menus](http://theroadtodelphi.wordpress.com/2013/11/11/the-vcl-styles-utils-project-now-supports-dialogs-and-popup-menus/)
* [VCL Styles Utils, Embarcadero Agreement and Delphi XE6](http://theroadtodelphi.wordpress.com/2014/04/21/vcl-styles-utils-embarcadero-agreement-and-delphi-xe6/)
* [VCL Styles Utils – Now supports the New Common Dialogs](https://theroadtodelphi.wordpress.com/2015/07/13/vcl-styles-utils-now-supports-the-new-common-dialogs/)
* [VCL Styles Utils and RAD Studio 10 Seattle](https://theroadtodelphi.wordpress.com/2015/09/02/vcl-styles-utils-and-rad-studio-10-seattle/)


## Important Note for RAD Studio 10 Seattle users.
 The Styling of the modern dialogs is not compatible with the Enable High DPI option of the Application manifest. You must uncheck this option if you want active the styling of the dialogs.

![https://cloud.githubusercontent.com/assets/11446959/9676542/bc76a2a2-52a3-11e5-8de6-376ae0164ec3.png](https://cloud.githubusercontent.com/assets/11446959/9676542/bc76a2a2-52a3-11e5-8de6-376ae0164ec3.png)
 