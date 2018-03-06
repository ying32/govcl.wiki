 **`如果是只在windows上使用lcl库或者linux、macOS上使用lcl可直接忽略下面所有的说明`**   



刚开始做这个项目的时候就想过这个问题，鉴于目前有网友问到了相关问题，那我也需要进行说明下（此说明不含Linux及MacOS下二进制）。  

首先，govcl本身是由go语言所开发的开源产品，在这点上并不存在什么法律问题，除非您违背了相关授权协议。   

其次，libvcl.dll是由Delphi所开发，因为Delphi是一个商业软件，因考虑到相关商业应用会给本人所带来风险，现在libvcl.dll已经改为 Delphi 10.2.1 Starter Edition编译了，Starter Edition为官方的**免费**版本，有着**有限的商业许可证**。根据Starter Edition的**有限商业许可证**，我不能再提供x64平台相关的二进制了，不然本人就需要承担相应风险了。  

Delphi 10.2.1 Starter Edition的**有限商业许可证**是针对开发者，而非使用者。在这里开发者即为我本人，使用者即为govcl用户。**libvcl本身是款开源+免费的，没有用到**有限的商业许可证**中所提到的"数据库"等有限制的组件。不存在销售govcl行为。所以并没有超出Starter Edition版本的**有限商业许可证**的限制，也就不存在什么问题了（如有懂法律的朋友可以指导下我这样解释有没有错误）。   

**如果自行编译libvcl，那么此时“使用者”即成为“开发者”，随之就需要“开发者”自行承担相应的法律风险。当然，Delphi正版用户除外。**  

引用官方关于Starter版本的说明：  

> What is Delphi Starter edition?  

> Delphi Starter is a great way to get started building high-performance applications for Windows without database connectivity. Delphi Starter includes a streamlined IDE, code editor, ultra-fast compiler, integrated debugger, two-way visual designers to speed development, hundreds of visual components, and a limited > commercial use license.
>
> Getting started on realizing your product vision or getting your startup off the ground can be difficult without seed capital or sales revenue. Outfitting developers with professional level tools can be cost prohibitive before you have product to sell. So the Delphi Starter Edition is both designed and priced to allow individuals and startups to bootstrap their vision until related revenues reach $1,000 at which point a specially priced Professional Edition license can be purchased.

> If you're an individual you may use Starter Edition to create apps for your own use and apps that you can sell until your revenues reach $1,000 per year. If you're a small company or organization without revenue (or up to $1,000 per year in revenue), you can also use the Starter Edition. Once your company's total revenue reaches US $1,000, or your team expands to more than 5 developers, you can move up to an unrestricted commercial license with a specially priced Professional edition license.  

以上是官方原话，可看[官方FAQ](https://www.embarcadero.com/products/delphi/starter-faq)   

**重点**  
> If you're an individual you may use Starter Edition to create apps for your own use and apps that you can sell until your revenues reach $1,000 per year.    
