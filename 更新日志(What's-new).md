## 下个版本

 -- govcl --

* 1、自动绑定事件增加：当“afterBindSubComponentsEvents=true”时自动设置组件的名称。 
* 2、libvcl: TThumbBarButton增加ButtonState属性。
* 3、更加完善的mp3Player例子。 
* 4、增加vcl.SelectDirectory3函数，用于简化vcl.SelectDirectory2函数。 

 -- res2go --

* 1、res2go添加“-pause”选项。主要用于集成在IDE内的。 

## v1.2.1  

2018-11-20  

 -- govcl --  

* 1、govcl增加的“arm”编译约束。
* 2、liblcl类补丁，兼容Delphi。
* 3、添加linux下获取当前系统语言。
* 4、win包添加新的winapi: SetForegroundWindow
* 5、libvcl库添加新的png解码器“TPortableNetworkGraphic”，用来兼容liblcl。
* 6、使用新的“hash”函数传递事件回调ID，解决上下文信息丢失问题。
* 7、修改liblcl窗口默认宽度=678和高度=321。
* 8、api包中不再直接公开eventCallbackMap、messageCallbackMap两个变量，并使用EventCallbackOf、MessageCallbackOf替代。
* 9、api包DSynchronize函数，当执行完后删除事件ID。
* 10、重构“事件关联”功能。
* 11、“事件关联”增加tag字段用于res2go共享事件，支持多个事件共享。
* 12、rtl包添加一个"IsNil"函数，用于判断interface{}为空。
* 13、libvcl与liblcl移除TGoEvent类型，改用方法地址替代TGoEvent 。
* 14、libvcl修改AllowDropFiles属性read方法不再使用变量。并修复样式改变的情况下失效问题。
* 15、liblcl使用宏简化事件代码。
* 16、添加一个新的TMiniWebview组件，支持liblcl/libvcl 32bit/64bit,  macOS32/cocoa接口。
* 17、调整exts/tools包中mactool，如果存在则复制$GOPATH/bin/liblcl.dylib至当前可执行文件目录。
* 18、liblcl:修复TCanvas.TextRect2。
* 19、添加新方法：TCanvas.TextRect3。
* 20、liblcl: TStringGrid、TDrawGrid、TValueListEditor添加OnDrawCell事件。
* 21、添加新枚举类型TGridOptionLz，用于liblcl库Grid控件Options属性。因为无法兼容Delphi。
* 22、添加一个新的drawgrid例子，见samples/grids/drawgrid。 
* 23、在非Windows下“LazyProc”