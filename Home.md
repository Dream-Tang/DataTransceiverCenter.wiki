# Welcome to the DataTransceiverCenter wiki!
# 1.运行环境的安装：  
DTC与三菱PLC通信，是通过调用三菱MX component4的dll库完成的，因此MX component4是必要的运行条件。  
* MX component4在三菱官网下载，安装序列号：117-570766844（测试可用）  
* win10系统新安装时（无.net3.5环境），先安装EnvMEL文件夹中的setup，然后安装MX component下的setup。
# 2.运行方式：  
1.MX component安装好之后，打开communicommunication setup utility  
![image](https://github.com/Dream-Tang/DataTransceiverCenter/assets/24229806/4b0d2870-9654-472d-8bb2-c9fea99d95f4)  
2.点击 wizard  
![image](https://github.com/Dream-Tang/DataTransceiverCenter/assets/24229806/87433a82-c01c-49c2-ac2c-1bac2cab6c7e)  
3.设置站号  
![image](https://github.com/Dream-Tang/DataTransceiverCenter/assets/24229806/09719212-bdb9-4cf3-954d-09e76e724a1b)  
4.设置完成后，测试连接，测试成功，则无问题  
![image](https://github.com/Dream-Tang/DataTransceiverCenter/assets/24229806/1d4b4924-03a1-4f38-b54e-6524f333cd3e)





# 一些可能出现的异常：
1.win10使用VS2022时，打开工程Form2，会出现white error screen。
![image](https://github.com/Dream-Tang/DataTransceiverCenter/assets/24229806/2941024b-69b6-4a68-b355-0ee57c5d12d8)
  
**_原因是使用了MX_4的组件，组件是32位的，而VS2022开始，将不再支持32位的组件，所以会产生错误，但是此错误只影响UI设计器，编译后的程序不受影响。推荐使用VS2019打开本工程。_**  
**_MX_5支持64位和32位，但MX_5的安装必须win10以上的系统，win7无法安装MX_5，已安装MX_5的，则不需再安装MX_4，MX_5包含有MX_4的组件。_**  
回复原文：
`Visual Studio 2022 and WinForms 32-bit .NET Framework components`
`Visual Studio 2022 is the first Visual Studio that runs as a 64-bit application. We received lots of requests to make this change and now you can open, edit, run, and debug the biggest and most complex solutions without running out of memory. This switch required fundamental architectural changes and there were some scenarios related to .NET Framework 32-bit components that we could not make work in Windows Forms designer.`

`In order to support .NET Core 3.1 and above we had to create an out of process designer. For .NET Framework, the designer remained in-process. The reason for that decision was to minimize breaking changes for 3-rd party controls that interact with Visual Studio. Since Visual Studio is now 64-bit, the .NET Framework-based designer now also runs in 64-bit, which means 32-bit code cannot be loaded at design time any longer. At the same time, to load controls for .NET Core, we created a new designer that runs out of process. Since that process can run as either a 32-bit or 64-bit process, it can be used with 32-bit controls . . So, for .NET 6, .NET 5, and .NET Core applications you have full designer support . But if you have a .NET Framework application that is referencing a 32-bit component, this component cannot be loaded in Visual Studio 2022 Windows Forms designer, and you will see a white error screen instead. This will not affect your end users, as your application will run just fine, it only affects the designer experience inside of Visual Studio.`

`In the future, we plan to add support for .NET Framework projects to the out of process designer. Once that support is available, it will be possible to load forms that have 32-bit specific dependencies in the designer.`

`Meanwhile there are a few ways to make your Forms show in the designer:`

`You can simply keep using Visual Studio 2019 for forms that have references to 32-bit components until we add support for .NET Framework projects to the out of process designer.`
`If you are an author of the component you are using, rebuild it for ‘x64’ for native components or ‘Any CPU’ for managed code. For managed code, the procedure should be very straight forward.`
`If a 32-bit component cannot be rebuilt, you can create a “design” configuration of the project, which targets 64-bits and where the 32-bit component is replaced with a 64-bit placeholder. This particular component will not be available at design time but the rest of the UI will be.`
`If you are using a third-party component, reach out to the author and ask them to provide an ‘x64’ or ‘Any CPU’-version of it.`
`For some cases, such as Visual Basic 6, producing 64-bit is not an option because they are legacy controls that don’t have an implementation on 64-bit CPU. We would suggest finding a .NET substitute for the component that provides similar functionality.`
