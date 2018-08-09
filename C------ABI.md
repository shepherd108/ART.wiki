# 0 目标
* 在Itanium平台上实现C++编译的互操作：我们想让用户可以用不同的编译器构建的可重定位的目标文件可以链接在一起，甚至可以交付通用的DSO。这个目标意味着需要在一下方面达成共识：
1. 数据表示
2. 目标文件表示
3. 库的API
* ISO 标准的C++：最高优先级是可用性以及符合标准的代码的性能。这些不应该为了语言的扩展性或者一些既有实现而去牺牲它们
* 相比另一些方面，有些方面更容易达成一致。“如果无法达成完美，我们应该尽可能的获取更多的可操作性”，我们的优先级应该基于这一原则。也就是说，相比没有任何互操作性，我们宁可通过一些限制来获得具备互操作性的代码。因而我们采取如下的优先级：
1. 需要修改基础ABI从而可能影响其他语言、进而不就就变为不可能的项。例如异常处理、栈的回溯、ELF修改或者扩展
2. 某些关键特性的差异导致任何的C++目标文件变得不可移植。例如数据的布局和调用约定
3. 某些很少使用特特性，如果用户避免使用这些特性会获得更好的可移植性。例如多线程。
4. 一些外围的特性，对用户如何做以得到可移植性是明确的，并且易于实现。例如非显式的内嵌-编译器认为可以关闭
5. 工具接口，它们影响用户如何构建代码，而不是他们构建的内容。例如编译的命令行
* 允许不兼容的实现共存的机制或者是方法

# 1 简介
C++ ABI指的是C++代码的使用者和实现代码的系统和库之间的接口。包括：
1. C++数据对象的内存布局，包括内置的和用户自定义的数据类型，以及编译器内部生成的对象，比如虚拟表(virtual tables)
2. 函数调用接口
3. 异常处理接口
4. 全局命名
5. 各种对象代码约定

## 1.1 定义
Aggregate is an array or a class with 
1. no user-defined constructors
2. no private or protected non-static data members
3. no base classes 
4. no virtual functions

POD (Plain Old Data) is an aggregate :
1. with *NO* user-defined copy-assignment operator or destructor
2. NONE of its nonstatic members is a non-POD class, array of non-POD, or a reference

* alignment of a type T ( or object X)
* baseclass of a class T
* base object destructor of a class T
