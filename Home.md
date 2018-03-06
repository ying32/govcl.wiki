### 关于

由于现有第三方的Go UI库不是太庞大就是用的不习惯，或者组件太少。就萌生了自己写一个UI库的相法Delphi有些许多优秀的VCL组件，不拿来使用太可惜了。所以就索性做了一套。目前支持Win32、Win64、Linux64、MacOS32(对于Linux64、MacOS32提供有限的组件、属性及函数方法的支持)。   

**需要注意：因Delphi商业许可证限制，故目前不再提供x64目标的预编译二进制(libvclx64.dll)，自行编译libvcl的话，需要自行承担相应法律问题（正版用户除外）。x86目标二进制不受影响。Linux与MacOS平台二进制(liblcl.so、liblcl.dylib)不受Delphi的限制，因为不是使用Delphi进行开发的**，[Windows上不想使用Delphi二进制解决办法。](https://gitee.com/ying32/govcl/wikis/pages?title=%E4%B8%8D%E6%83%B3%E4%BD%BF%E7%94%A8Delphi%E4%BA%8C%E8%BF%9B%E5%88%B6%E6%80%8E%E4%B9%88%E5%8A%9E&parent=FAQ)

也许有些朋友会觉得很怪异为什么不使用QT或者HTML方面的做。一来是QT本身太过于庞大也不是很熟悉。至于为什么不用HTML的方案，主要是因为个人偏向于原生的，简洁不附带一堆东西。  

### 支持的系统版本  

* Windows 
`Windows XP`、`Windows7`、`Window10`  
  * 目前只对Windows Vista之上系统比较友好，对Windows XP有些问题。主要是因为uxtheme.dll引起的，相关解决方法见[FAQ](https://gitee.com/ying32/govcl/wikis/pages?title=Windows-XP%E4%B8%8B%E5%85%B3%E9%97%AD%E6%97%B6uxtheme.dll%E9%94%99%E8%AF%AF%E5%AF%B9%E8%AF%9D%E6%A1%86%E8%A7%A3%E5%86%B3%E6%96%B9%E6%B3%95&parent=FAQ)中的。 

* Linux  
已在`Ubuntu 16.04`、`Linux Mint 17.1`、`Deepin 15.5` 上测试通过  
* MacOS  
已在`macOS 10.12`上测试通过  

### 重要提醒

* Delphi(FreePascal)为**手动管理内存**，所以习惯于自动管理内存的朋友请特别留意。每个类都带有Free方法，用于释放Create所分配的内存。这里举几个例子进行下说明：  

```go
// 场景一，不指定Owner
// button的Owner为nil，需要手动调用button.Free()方法进行释放。
// 一般只有继承自TComponent的才拥有Owner。
button := vcl.NewButton(nil)
button.Free()

// 场景二，指定Owner, Owner可为自己的Parent或者Root，一般Delphi从dfm中构建UI时指定的为Root，即TForm实例。
// button的Owner指定了mainForm，那么此时在mainForm初销毁前会自动调用button.Free()
button := vcl.NewButton(mainForm)

// 场景三
// 无Owner，此类都全都需要手动调用实例的Free方法。
ico := vcl.NewIcon() 
ico.Free()

// 场景四
// 因为CreateForm方法为内部所封装，Owner已经自动指定了TApplication的实例，所不需要手动调用Free方法。
mainForm := Application.CreateForm()

```



### 使用方法

> go get gitee.com/ying32/govcl  

```go
package main

import (
   "gitee.com/ying32/govcl/vcl"
)

var (
   mainForm *vcl.TForm
)

func main() {
    vcl.Application.Initialize()
    mainForm = vcl.Application.CreateForm()
    mainForm.SetCaption("Hello")
    mainForm.ScreenCenter()
    vcl.Application.Run()
}
```