# Netty中的线程模型

1. Reactor单线程模型——类似于NIO中Selector

2. Reactor多线程模型： 有一组NIO线程处理IO操作（requert -> Reactor 单线程负责收 -> Reactor线程池 -> Channel）

3. 主从线程模型：一组线程池接收请求，一组线程池处理IO