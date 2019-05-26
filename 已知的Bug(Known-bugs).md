### VCL的Bugs(Bugs from VCL)


### LCL的Bugs(Bugs from LCL)

* 1、Linux Mint 17下最小化托盘后(隐藏了主窗口)，主窗口不能显示出来
* 2、Windows下`TreeView`、`TSpeedButton`等丢失Thumb（dev分支已经解决此问题）。
* 3、TabSheet背景问题（dev分支已经解决此问题）。
* 4、MacOS及Linux下`TPageControl`隐藏`TabVisible`后不能显示。
* 5、MacOS及Linux不能正确设置资源窗口中Form的`Position`（解决办法：通过手动调用`Form.ScreenCenter()`方法来设置）。
* 7、MacOS下`TCheckListBox`禁用不生效。
* 8、MacOS下carbon组件库`TRadioButton`不能访问或者设置`ItemIndex`、`Items`属性，解决办法参考（samples/rproxy例程）。
* 9、liblcl下的`TCustomGrid`控件`SetRowCount`初始时要不就不调用，要不就设置为1行，这个问题是从2.0版本开始的，看了源代码里面将0改为1了，不然就会报"FixedRows can't be > RowCount"。