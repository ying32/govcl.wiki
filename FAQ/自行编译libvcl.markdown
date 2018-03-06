libvcl工程源码位于%GOPATH%\src\gitee.com\govcl\libvcl目录。   
`libvcl限仅于windows，对于linux与macOS的源码(liblcl)暂时未公开。`     

编译步骤：  


* 1、安装好Delphi 10.2.1(10.2，或许Delphi XE7-XE8也有可能能编译过，我没有得试哦)。  
* 2、双击vcl.dproj或者vcl.dpr在IDE中打开工程。  
* 3、在右边Project Manager的File列表中选择Build Configurations为Release。
* 4、在右边Project Manager的File列表中选择Target Platforms (32-bit Windows或者64-bit Windows)。  
* 5、按下Ctrl+F9（或直接在Release配置右键，选择Make或者Build）。  

因为配置中设置了相关编译后的操作，编译完后的二进制可以在以下目录查看  

> %GOPATH%\bin\libvcl.dll  
> %GOPATH%\bin\libvclx64.dll    
> %GOPATH%\src\gitee.com\ying32\bin\win32\libvcl.dll  
> %GOPATH%\src\gitee.com\ying32\bin\win64\libvclx64.dll    


**注：源码无第三方依赖库，安装好相关版本Delphi后直接编译即可。**