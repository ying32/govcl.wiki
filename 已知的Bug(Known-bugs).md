### VCL的Bugs(Bugs from VCL)


### LCL的Bugs(Bugs from LCL)

* 1、Linux Mint 17下最小化托盘后(隐藏了主窗口)，主窗口不能显示出来
* 2、Windows下TreeView、TSpeedButton丢失Thumb。
* 3、TabSheet背景问题（解决办法：可在每个TSheet上放一个TPanel解决）。
* 4、MacOS及Linux下TPageControl隐藏TabVisible后不能显示。
* 5、MacOS及Linux不能正确设置资源窗口中Form的Position（解决办法：通过手动调用Form.ScreenCenter()方法来设置）。
* 7、MacOS下TCheckListBox禁用不生效。
* 8、MacOS下carbon组件库TRadioButton不能访问或者设置ItemIndex、Items属性，解决办法参考（samples/rproxy例程）。