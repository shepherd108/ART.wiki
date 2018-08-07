# 0 Application Binary Interface for ARM Architecture
  ARM ABI是一系列标准的组合，有一些标准是开放的，有一些是特定于ARM的，这些标准规范了各种基于ARM的运行环境下（从直接基于ARM到ARM Linux）开发工具和二进制文件之间的相互操作。

  为二进制文件制定互操作标准需要在多个方面对代码生成本身制定标准。所以基础标准主要面向C和C++编译器、链接器和运行库的编写者。简单说，没有相互兼容的“可冲定位”文件，就没有相互兼容的可执行文件。

包括以下部分：
  * ARM过程调用标准(ARM Procedure Call Standard, APCS)
  * ARM ELF
  * ARM DWARF
  * 基础平台ABI(Base Platform ABI)
  * C++ ABI
  * Runtime ABI
  * C library ABI

# 一些术语
  **Application Binary Interface, ABI**指的是：
  * 程序在特定的环境中运行所必须遵循的规范，例如 Linux ABI for the ARM Architecture
  * 或者是为了能够静态的链接和生成可执行文件，独立生成的“可重定位”文件必须遵循的一些规范中，一个特定的方面。比如C++ ABI for the ARM Architecture， Runtime ABI for the ARM Architrecutre， C Libarary ABI for the ARM Architecture

  **Core registers**，核心寄存器，指的是ARM架构下进行编程，可以见到的通用寄存器，通常包括r0-r12, SP, LR, PC和 CPSR

# 1 ARM架构下的过程调用标准(AAPCS)
AAPCS规范了一下内容：
* C和C++语言中数据类型的字节长度、对齐方式、内存布局，包括基础数据类型、结构体、枚举、比特域等类型
* C++里面的特定基础类型（引用和指针）
* 公开函数之间怎么传递控制和数据。对一个函数来说，如果另一个和它独立编译的函数和对这个函数是如何编译一无所知的另外一个函数都可以对它发起调用(只要它们都符合AAPCS)，那么就说这个函数是公开的（public）。
如果函数F公开性是在程序中显示的表达的，比如通过使用#pragma或是__export、__declspec(dllexport)等标注了，我们也会用导出的(exported)来描述这个函数。
* 运行时刻栈的使用方式，以及栈的哪些方面是恒定的。

# 2 C++ ABI for the ARM architecture
包含4个部分：
* 通用性的C++ ABI
  1. C++如何基于基本数据结构对高级数据结构进行内存布局
  2. 需要进行拷贝构造的类在进行函数调用的时候，是如何作为参数或者返回结果进行传递的
  3. 运行时刻类型信息(RTTI)的具体内容
  4. 对象构造和销毁必需的API
  5. 名字是怎么作为ELF符号进行链接和表示的（name mangling）
  通用性的C++ ABI引用了一个安腾架构的规范来描述异常处理，这部分内容需要在ARM架构下做重新的定义

* C++ ABI在ARM架构下的一些补充，主要描述ARM架构下于通用标注的差异以及对通用规范的解释
* 单独描述ARM架构下异常处理的文档
* 异常处理组件的实现标本，包括：语言无关的调用回溯、一个C++语义模块、ARM特定的C++函数


# 3 Base Platform ABI for the ARM Architecture
**这是描述“可执行文件”和执行它们的系统之间接口的基本标准。可执行文件包括动态共享目标文件、动态链接库(DLL)等.**






