The VCL Styles Utils allows style the [Task Dialogs](http://msdn.microsoft.com/en-us/library/windows/desktop/bb787471%28v=vs.85%29.aspx) and all the [TaskDialog based Message dialogs](http://docwiki.embarcadero.com/Libraries/XE7/en/Vcl.Dialogs.TaskMessageDlg). In order to activate this feature those units must be included in the VCL Application.

<lu>
 <li><a href='https://github.com/RRUZ/vcl-styles-utils/blob/master/Common/Vcl.Styles.Utils.Forms.pas'>Vcl.Styles.Utils.Forms</a></li>
 <li><a href='https://github.com/RRUZ/vcl-styles-utils/blob/master/Common/Vcl.Styles.Utils.SysStyleHook.pas'>Vcl.Styles.Utils.SysStyleHook</a></li>
 <li><a href='https://github.com/RRUZ/vcl-styles-utils/blob/master/Common/Vcl.Styles.Utils.SysControls.pas'>Vcl.Styles.Utils.SysControls</a></li>
 <li><a href='https://github.com/RRUZ/vcl-styles-utils/blob/master/Common/Vcl.Styles.Hooks.pas'>Vcl.Styles.Hooks</a></li>
</lu>

**Note : the Task Dialogs only are available since Windows Vista.**

### Screenshots ###

Native Task Dialog

![](https://theroadtodelphi.files.wordpress.com/2014/10/2014-10-09-09_48_43-vcl-styles-utils-ttaskdialogs-demo.png)

Task Dialog with VCL Styles enabled

![https://theroadtodelphi.files.wordpress.com/2014/10/2014-10-09-09_58_55-vcl-styles-utils-ttaskdialogs-demo.png](https://theroadtodelphi.files.wordpress.com/2014/10/2014-10-09-09_58_55-vcl-styles-utils-ttaskdialogs-demo.png)

### Related articles ###

* [VCL Styles Utils – Now supports the TTaskDialog component](http://theroadtodelphi.wordpress.com/2014/10/09/vcl-styles-utils-now-supports-the-ttaskdialog-component/)

## Important Note for RAD Studio 10 Seattle users.
 The Styling of the task dialogs is not compatible with the Enable High DPI option of the Application manifest. You must uncheck this option if you want active the styling of the dialogs.

![https://cloud.githubusercontent.com/assets/11446959/9676542/bc76a2a2-52a3-11e5-8de6-376ae0164ec3.png](https://cloud.githubusercontent.com/assets/11446959/9676542/bc76a2a2-52a3-11e5-8de6-376ae0164ec3.png)