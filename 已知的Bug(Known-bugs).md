### VCL的Bugs(Bugs from VCL)

* TJumpList组件的CustomCategories在windows10的某些版本出现了异常。  
* TTaskbar组件DoThumbPreviewRequest，当启用了TabProperties的CustomizedPreview值时会错误，不能设置成功。

### LCL的Bugs(Bugs from LCL)

* Linux Mint 17下最小化托盘后(隐藏了主窗口)，主窗口不能显示出来
* MacOS及Linux下`TPageControl`隐藏`TabVisible`后不能显示。
* MacOS及Linux不能正确设置资源窗口中Form的`Position`（解决办法：通过手动调用`Form.ScreenCenter()`方法来设置）。
* MacOS下`TCheckListBox`禁用不生效。
* MacOS下carbon组件库`TRadioButton`不能访问或者设置`ItemIndex`、`Items`属性，解决办法参考（samples/rproxy例程）。
* MacOS下cocoa组件库`TCustomButton`不能设置高度问题。  
* liblcl下的`TCustomGrid`控件`SetRowCount`初始时要不就不调用，要不就设置为1行，这个问题是从2.0版本开始的，看了源代码里面将0改为1了，不然就会报"FixedRows can't be > RowCount"。 
