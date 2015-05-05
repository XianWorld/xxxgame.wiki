
### References

* [Netty 5用户指南](http://ifeve.com/netty5-user-guide/)
* [Netty: A Different Kind of Web(Socket) Server](https://keyholesoftware.com/2015/03/16/netty-a-different-kind-of-websocket-server/): You can find the fully functional code [here](https://github.com/jwboardman/khs-stockticker).
* [netty-mina深入学习与对比（一）](http://hongweiyi.com/2014/05/netty-mina-in-depth-1/)
* [netty-mina深入学习与对比（二）](http://hongweiyi.com/2014/05/netty-mina-in-depth-2/)
* [code4craft/netty-learning](https://github.com/code4craft/netty-learning)
* [Scalable IO in Java](http://gee.cs.oswego.edu/dl/cpjslides/nio.pdf)
* [Netty5.0架构剖析和源码解读](http://vdisk.weibo.com/s/C9LV9iVqH13rW/1391437855)
* [IO - 同步，异步，阻塞，非阻塞 （亡羊补牢篇）](http://blog.csdn.net/historyasamirror/article/details/5778378)
* [网络编程之nagle算法和TCP_NODELAY](http://blog.csdn.net/historyasamirror/article/details/6423235)
* [网络编程之KeepAlive vs. heart-beat](http://blog.csdn.net/historyasamirror/article/details/6419916)
* [网络编程之 keepalive](http://blog.csdn.net/historyasamirror/article/details/5526486)
* [epoll“传说中”的性能](http://blog.csdn.net/historyasamirror/article/details/5833259)
* [Reactor pattern](http://en.wikipedia.org/wiki/Reactor_pattern)
* [Reactor – An Object Behavioral Pattern for Demultiplexing and Dispatching Handles for Synchronous Events](http://www.cs.wustl.edu/~schmidt/PDF/reactor-siemens.pdf)
* [高性能网络编程6–reactor反应堆与定时器管理](http://blog.csdn.net/russell_tao/article/details/17452997)
* [纳格算法](http://zh.wikipedia.org/wiki/%E7%B4%8D%E6%A0%BC%E7%AE%97%E6%B3%95)
* [Mina](http://mina.apache.org/)

### Projects

#### [coderplay/nfs-rpc](https://github.com/coderplay/nfs-rpc)

An Abstract High Performance RPC Framework with mina/netty/grizzly/aio implemenation.

#### [longshine/Mina.NET](https://github.com/longshine/Mina.NET)

.NET implementation of Apache MINA. I like the ideas in it, simple yet functional, but I failed to find one in .NET, finally I created one.

Mina.NET is a network application framework which helps users develop high performance and high scalability network applications easily. It provides an abstract event-driven asynchronous API over various transports such as TCP/IP via async socket.

Mina.NET is often called:

* NIO framework library,
* client server framework library, or
* a networking socket library
Features

Mina.NET is a simple yet full-featured network application framework which provides:

* Unified API for various transport types:
* TCP/IP & UDP/IP via .NET asynchronous socket
* Serial communication (RS232)
* Loopback (in-application pipe) communication
* You can implement your own!
* Filter interface as an extension point;
* Low-level and high-level API:
* Low-level: uses IoBuffers
* High-level: uses user-defined message objects and codecs
* Highly customizable thread model:
* Single thread
* One thread pool
* More than one thread pools
* Out-of-the-box SSL · TLS
* Overload shielding & traffic throttling
* Stream-based I/O support via StreamIoHandler

[Mina.NET: a network application framework](https://mina.codeplex.com/)

#### [Astn/JSON-RPC.NET](https://github.com/Astn/JSON-RPC.NET)

JSON-RPC.Net is a high performance Json-Rpc 2.0 server, leveraging the popular JSON.NET library. Host in ASP.NET, also supports sockets and pipes, oh my!

Requirements

dotnet 4.0 or mono