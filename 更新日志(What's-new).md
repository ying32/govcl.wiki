#### v1.2.0  

2018-11-05  

  * 1、修复liblcl在linux和macOS下在协程中使用vcl.ShowMessage或其它模态窗口时应用程序崩溃问题。bug提交来源于issues #14。  

2018-11-03  

  * 1、限制govcl最要低要求go1.9.0；
  * 2、res2go增加新的选项“-outbytes”。 
  * 3、res2go添加新特性, 私有字段，详见“res2goTest”例子。
  * 4、修复了xunleidownloader例子中的bug。
  * 5、多国语言包修改："RegisterLibResouces"的调用移至包内init函数，以后不再需要手动注册了并移除“RegisterLibResouces”函数。
  * 6、“api.DSynchronize”增加互斥锁。防止多个go协程更新造成崩溃问题。
  * 7、res2go说明中增加集成到Delphi/Lazarus IDE的方法。
  * 8、res2go “输入”、“输出”默认目录使用相对路径。
  * 9、添加新组件：TSpinEdit。并更新stdcontrols例程用于演示新组件。
  * 10、“win”包增加资源相关的api和类型。
  * 11、res2go添加支持“TSpinEdit”组件导出。
  * 12、增加窗口的消息捕获事件“OnWndProc”。用法例子见“messageTest”。 
  * 13、添加一个新的“message”包，里面包含windows消息常量（linux、MacOS也可用）和VCL消息常量。用法例子见“messageTest”。 
  * 14、“win”包增加新api"GetModuleFileNameExW"。 
  * 15、更新windowsProcess和multilanguage例程。
  * 16、更新go编译约束。