## 下个版本，dev分支(Next version, dev branch)
**Please use Google Translate if your native language is not Chinese.**   


 -- govcl --    

* 增加：liblcl：部分控件增加ParentBackground属性  
* 修改：调整资源窗口构建部分   
* 移除：移除掉原来自己处理缩放相关（vcl.Application.SetFormScaled无效了，待我有2k显示器后再测试这个问题）   
* 增加：liblcl添加支持Linux下Webbrowser组件（原TMiniWebview）。  
* 增加：添加一个listviewitemedit例子，用于双击项目直接编辑数据。  
* 增加：win包：添加一些windows下TListView API。  
* 增加：对types包中的一些类型定义增加了一些对应的方法函数。  
* 修改：调整go字符串与libvcl/liblcl交互的方式。  
* 增加：TMiniWebview增加一个SetIEVersion方法，限Windows。
* 增加：rtl包中增加了一些文件名相关的函数。  
* 修改：dylib改变为子模块，并移动到github.com/ying32/dylib
* 尝试支持windows 64位的内存dll加载模式。 
* TAction和TMenuItem组件添加AutoCheck属性。 

 -- res2go --   

## v1.2.7  

 -- govcl --  

* 修复：修复go版本>=1.13时，liblcl中字符串被GC回收问题。
* 修改：更新miniblink扩展包，测试x64基本没问题，但x86仍有会有错误框弹出。
* 修改：自动绑定事件中， TFrame的初始事件名称为OnFrameCreate。    
* 修复：liblcl：尝试修复MacOS下文本控件Text属性中文错误问题。   
* 修改：liblcl：切换至Lazarus 2.0.6版本编译，[Fixes for 2.0.6](https://wiki.freepascal.org/Lazarus_2.0_fixes_branch#Fixes_for_2.0.6_.28merged.29)。   
* 调整：文本控件超大字符串获取问题。  

 -- res2go --   

* 修复：修复TFrame可能转换不正确。   

## v1.2.6.4

 -- govcl --  

* 删除：libvcl/liblcl：不再导出"DGetParam"函数，使用go原生获取。  
* 修改：libvcl/liblcl："SendEventSrc"函数调整为最大支持12个参数，与导出的”MySyscall“函数支持参数个数保持一致。  
* 调整：govcl最低要求liblcl或者libvcl二进制版本为1.2.6。  
* 增加：添加支持Window 32位libvcl/liblcl内存加载方式。需要在编译命令中加入`-tags memorydll`标识，具体请参见gitee上的WIKI和例子。  
* 增加：添加一个Windows 32位下内存加载libvcl/liblcl示例：memloaddll。  
* 增加：添加一个TValueListEditor示例valuelisteditor。
* 增加：添加一个Windows下注册全局热键示例：registerHotKey。
* 增加：win包添加一些注册热键相关的常量与API。
* 增加：rtl包添加一个ShiftStateToWord函数。
* 增加：添加一个自绘时钟示例（见samples/clock示例）。
* 增加：新增TComboBoxEx、TFrame及相关类、属性、方法、事件。
* 调整：可从资源中加载TFrame（见samples/res2goTest/Test示例）。
* 增加：添加一个TComboBoxEx组件示例。
* 修复：修复部分控件 GetTextBuf、GetSelTextBuf不生效问题。
* 修复：修复部分控件的Text属性因为超大字符串造成内存访问错误。

 -- res2go --  

* 增加：支持TComboBoxEx导出，添加默认构造方法。

## v1.2.5 

 -- govcl --  

* 新增：增加一个listviewadv1例子。  
* 新增：liblcl：添加部分控件的“AddItem”方法。  
* 修复：liblcl：“TDateTime”时区问题。
* 新增：liblcl：支持“TCalendar”构建（实际为“TMonthCalendar”）。  
* 新增：libvcl：添加兼容Lazarus设计器的TCalendar类。
* 新增：liblcl：为所有继承自TControl的组件添加“Margins”属性。
* 新增：liblcl：添加兼容Delphi的“TMargins”类。
* 修改：独立vcl.ThreadSync的回调。 
* 修改：libvcl：使用SendMessage替代TThread.Synchronize，用来解决某些情况下异常问题，并保留原有方法并命名为vcl.ThreadSyncVcl。 
* 增加：新增一个扩展组件机制，在不修改原govcl代码的情况下扩展组件，演示例程为myext。

 -- res2go --  

* 修复：遇到字符串的“+”符号时异常问题。
* 增加：支持liblcl“TCalendar”组件导出。 
* 修改：支持指定组件包名。

## v1.2.4 

 -- govcl --

* 修复： Windows下liblcl某些控件不能正确应用Windows Theme问题。
* 新增：`win`包添加Windows API: `EnumWindows`、`EnumChildWindows`、`SetBkMode`以及一些Windows下ListView常量。。 
* 新增：添加一个simplelibvlc测试例程（已在Windows、MacOS、Linux Mint下测试通过，linux表现不佳）（主要测试可行性）。 
* 调整：由于sourceforge.net已经可以访问，liblcl macOS下的二进制已经由2.0.2编译。
* 新增：添加一个新包`floatpatch`：用于解决syscall不能返回浮点结果的问题（不支持arm）。 
* 修改：Windows下的libvcl和liblcl移除`TMiniWebView`的边框和鼠标右键支持。
* 新增：添加`GetGDKWindowXID`解决linux下获取控件的X11 ID。
* 新增：添加一个新例子：listviewadvcustomdraw。
* 新增：添加TForm的ShowInTaskBar属性(用来兼容Lazarus)。  
* 新增：Windows下的TMiniWebView添加ExecuteScript、ExecuteJS、LoadHTML方法及OnJSExternal事件，用法参考samples\miniwebview例子。 
* 新增：添加一个新的组件：TTaskDialog以及TTaskDialog对应例子samples\taskdialog。
* 修改：进一步完善macOS下TMiniWebview组件并移除carbon支持。
* 重要：不再提供macOS 32位的预编译二进制liblcl.dylib了，如有需要可自行编译。

 -- res2go --

* 修复：res2go内存访问错误。
* 调整：提前`-outres`参数语句
* 调整：加载dfm、lfm、lpr、dpr文件访问