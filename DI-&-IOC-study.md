## Technology

* [Composition Root](http://blog.ploeh.dk/2011/07/28/CompositionRoot/)
* [Inversion of Control containers and the Dependency Injection pattern](http://www.martinfowler.com/articles/injection.html) on Martin Fowler's website.
* [Design Patterns: Dependency Injection](https://msdn.microsoft.com/en-us/magazine/cc163739.aspx) in MSDN Magazine.
* [Loosen Up: Tame Your Software Dependencies for More Flexible Apps](https://msdn.microsoft.com/en-us/magazine/cc337885.aspx) in MSDN Magazine.

## C# & .Net

### [patterns & practices: Prism](https://compositewpf.codeplex.com/)

Prism provides guidance designed to help you more easily design and build rich, flexible, and easy-to-maintain Windows Presentation Foundation (WPF) desktop applications, Silverlight Rich Internet Applications (RIAs), and Windows Phone 7 applications. Using design patterns that embody important architectural design principles, such as separation of concerns and loose coupling, Prism helps you to design and build applications using loosely coupled components that can evolve independently but that can be easily and seamlessly integrated into the overall application. These types of applications are known as composite applications.

Prism includes reference implementations, QuickStarts, reusable library code (the Prism Library), and extensive documentation. This version of Prism targets the Microsoft .NET Framework 4.0 and Silverlight 4 and includes new guidance around the Model-View-ViewModel (MVVM) pattern, navigation, and the Managed Extensibility Framework (MEF). Because Prism is built on the .NET Framework 4.0 (which includes WPF) and Silverlight 4, familiarity with these technologies is useful for evaluating and adopting Prism.

**Other containers: Castle Windsor, StructureMap, and Spring.NET, Pico and Avalon**

### [Caliburn-Micro/Caliburn.Micro](https://github.com/Caliburn-Micro/Caliburn.Micro)

A small, yet powerful framework, designed for building applications across all XAML platforms. Its strong support for MV* patterns will enable you to build your solution quickly, without the need to sacrifice code quality or testability.
http://caliburnmicro.com/

### [patterns & practices - Unity](http://unity.codeplex.com/)

The Unity Application Block (Unity) is a lightweight extensible dependency injection container with support for constructor, property, and method call injection.

Unity addresses the issues faced by developers engaged in component-based software engineering. Modern business applications consist of custom business objects and components that perform specific or generic tasks within the application, in addition to components that individually address cross cutting concerns such as logging, authentication, authorization, caching, and exception handling. 

### [ninject/Ninject](https://github.com/ninject/ninject) :1234:

Ninject is a lightning-fast, ultra-lightweight dependency injector for .NET applications. It helps you split your application into a collection of loosely-coupled, highly-cohesive pieces, and then glue them back together in a flexible manner. By using Ninject to support your software's architecture, your code will become easier to write, reuse, test, and modify.

### [Castle Project](http://www.castleproject.org/container/index.html)

### [StructureMap](http://structuremap.sourceforge.net/Default.htm)

### [Spring.NET](http://www.springframework.net/)

## Unity3D

### [StrangeIoC](https://www.assetstore.unity3d.com/en/#!/content/9267)

A lightweight, extensible Inversion-of-Control micro-framework, written specifically for C# and Unity

* * Website

Key features
* Core framework lets you bind anything to anything
* Dependency Injection: Map singletons, values, factories and names; Setter/constructor DI; DI MonoBehaviours; Tag preferred constructor; Postconstruct; Polymorphic binding; Performant reflection
* Shared event bus: communicate with any point in your app
* Map events to Commands/Sequences to separate business logic
* View mediation
* Optional MVCS
* Multiple contexts with cross-context bus
* Don't see just what you need? Easy to extend!

* [strangeioc/strangeioc](https://github.com/strangeioc/strangeioc)
Current version: v0.7.0

Website: http://strangeioc.github.io/strangeioc/


> Strange attractors create predictable patterns, often in chaotic systems.

Strange is a super-lightweight and highly extensible Inversion-of-Control (IoC) framework, written specifically for C# and Unity. We've validated Strange on web, standalone, and iOS, and Android.

* [Overview](http://strangeioc.github.com/strangeioc/exec.html)
* [StrangeIoC documentation](http://strangeioc.github.com/strangeioc/docs/html/index.html)
* [The Big, Strange How-To](http://strangeioc.github.com/strangeioc/TheBigStrangeHowTo.html)
* [Do you use RobotLegs? You're in luck! This Strange page is for you!](http://strangeioc.github.com/strangeioc/rl.html)
* [FAQ](http://strangeioc.github.com/strangeioc/faq.html)
* [Feature requests/Bug reports](https://github.com/strangeioc/strangeioc/issues)

### [MinIOC - An IOC framework for Unity](https://www.assetstore.unity3d.com/en/#!/content/25562)

MinIOC is a small but flexible C# IOC framework that is fully compatible with Unity.
If you are new to IOC, have a look here

With MinIOC, you can specify all your modules (http service, score service ...) in a context and the framework will automatically inject the required dependencies on the objects that need them.

Main features:
- support injection by constructor, method and properties
- handles instantiation of MonoBehaviours
- handles instantiation of prefabs
- create sub contexts to specify modules of your application
- inject dependencies on existing objects
- includes a sample projectto get you started

[Minioc Wiki](https://bitbucket.org/Baalrukh/minioc/wiki/Home)

### [sebas77/Svelto](https://github.com/sebas77/Svelto)

Svelto IoC Container is the evolution of my first IoC container that I created as Proof of concept. Svelto IoC is extensively used in the project I am working on Robocraft (http://www.robocraftgame.com)

Please read my blog post for more information: http://www.sebaslab.com/svelto-inversion-of-control-container/

The ad hoc example can be found here: https://github.com/sebas77/Svelto-IoC-Example

* [IoC Container for Unity3D – part 1](http://www.sebaslab.com/ioc-container-for-unity3d-part-1/)
* [IoC Container for Unity3D – part 2](http://www.sebaslab.com/ioc-container-for-unity3d-part-2/)
* [The truth behind Inversion of Control – Part I – Dependency Injection](http://www.sebaslab.com/the-truth-behind-inversion-of-control-part-i-dependency-injection/)