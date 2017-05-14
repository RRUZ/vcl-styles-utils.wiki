The [Vcl.Styles.NC](https://github.com/RRUZ/vcl-styles-utils/blob/master/Common/Vcl.Styles.NC.pas) unit allows add controls in the Non Client Area of the forms through the TNCControls component, you can try a sample application [here](https://github.com/RRUZ/vcl-styles-utils/tree/master/Demos/Vcl%20Styles%20Utils%20NC%20(Demo%20App)).

### sample code ###
The next code shows how add a button to the title bar of the form.

```delphi
procedure TForm1.FormCreate(Sender: TObject);
begin
 NCControls := TNCControls.Create(Self);
 //Set the image list
 NCControls.Images := ImageList1;
 //Add a NC Button
 NCControls.Controls.AddEx<TNCButton>;
 //Set the style of the button
 NCControls[0].GetAs<TNCButton>.Style := nsSplitButton;
 //Set the style of the image
 NCControls[0].GetAs<TNCButton>.ImageStyle := isGrayHot;
 NCControls[0].GetAs<TNCButton>.ImageIndex := 3;
 //Set the bounds
 NCControls[0].BoundsRect := Rect(30,5,100,25);
 NCControls[0].Caption := 'Menu';
 //Assign the menu and events.
 NCControls[0].GetAs<TNCButton>.DropDownMenu:= PopupMenu1;
 NCControls[0].GetAs<TNCButton>.OnClick := ButtonNCClick;
end;

```

#### Screenshoots ####

![http://theroadtodelphi.files.wordpress.com/2014/08/4.png](http://theroadtodelphi.files.wordpress.com/2014/08/4.png)
![http://theroadtodelphi.files.wordpress.com/2014/08/3.png](http://theroadtodelphi.files.wordpress.com/2014/08/3.png)

### Related Articles ###

* [VCL Styles Utils – New Feature : Non Client Area Controls](http://theroadtodelphi.wordpress.com/2014/08/24/vcl-styles-utils-new-feature-non-client-area-controls/)
* [VCL Styles Utils and NonClient Area – New features](https://theroadtodelphi.wordpress.com/2015/05/19/vcl-styles-nonclient-area-new-features/)