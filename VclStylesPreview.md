The **TVclStylesPreview** Component included in the <a href='https://github.com/RRUZ/vcl-styles-utils/blob/master/Common/Vcl.Styles.Ext.pas'>Vcl.Styles.Ext</a> unit allow you preview a VCL Style from a file or resource.

Check the next sample code

```delphi

 var 
  StyleName: string;
  SourceInfo: TSourceInfo;
  LStyle: TCustomStyleServices;
  FPreview: TVclStylesPreview;
 begin
  FPreview := TVclStylesPreview.Create(Self);
  FPreview.Parent := PanelPreview;
  FPreview.BoundsRect := PanelPreview.ClientRect;
  StyleName := 'Carbon';
 if (StyleName <>'') and (not SameText(StyleName, 'Windows')) then
 begin
   TStyleManager.StyleNames;//call DiscoverStyleResources
   LStyle := TStyleManager.Style[StyleName];
   FPreview.Caption := StyleName;
   FPreview.Style := LStyle;
   TVclStylesPreviewClass(FPreview).Paint;
 end;
 ....
 end;

```

![https://github.com/RRUZ/vcl-styles-utils/blob/master/images/VCLStyles_Previewer.png](https://github.com/RRUZ/vcl-styles-utils/blob/master/images/VCLStyles_Previewer.png)

Check out a sample application [here](https://github.com/RRUZ/vcl-styles-utils/tree/master/Vcl%20Styles%20Preview%20(Demo%20App)).