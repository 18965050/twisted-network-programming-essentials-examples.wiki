## Getting Started

### 安装
```python
pip install twisted		#安装Twisted
pip install PyOpenSSL	#使用SSL特性
pip install PyCrpyto	#使用SSH特性
```

### 验证
```python
import twisted
twisted.__version__

# 验证SSL特性
>>> import OpenSSL
>>> import twisted.internet.ssl
>>> twisted.internet.ssl.SSL

#验证SSL特性
>>> import Crypto
>>> import twisted.conch.ssh.transport
>>> twisted.conch.ssh.transport.md5
```

## Building Basic Clients and Servers

## Echo Server & Client
```python
# Echo Server
from twisted.internet import protocol, reactor

class Echo(protocol.Protocol):
    def dataReceived(self, data):
        self.transport.write(data)

class EchoFactory(protocol.Factory):
    def buildProtocol(self, addr):
        return Echo()

reactor.listenTCP(8000, EchoFactory())
reactor.run()

# Echo Client
from twisted.internet import reactor, protocol

class EchoClient(protocol.Protocol):
   def connectionMade(self):
       self.transport.write("Hello, world!".encode())

   def dataReceived(self, data):
       print("Server said:", data)
       self.transport.loseConnection()

class EchoFactory(protocol.ClientFactory):
   def buildProtocol(self, addr):
       return EchoClient()

   def clientConnectionFailed(self, connector, reason):
       print("Connection failed.")
       reactor.stop()

   def clientConnectionLost(self, connector, reason):
       print("Connection lost.")
       reactor.stop()

reactor.connectTCP("localhost", 8000, EchoFactory())
reactor.run()
```

### 事件驱动编程
事件驱动编程, 程序流是由外部事件控制. 通常来说, 会有个事件循环(*event loop*),并且当事件触发时, 调用callback函数. 

除了事件驱动模型外, 还有单线程同步模型和多线程模型. 
![3种模型](attachment/img/1/singlethread-multithread-eventdriven-models.png)

### Reactor
twisted的核心是reactor事件循环. 它会等待并派发事件到等待的事件处理器.  Twsited会小心的处理不同系统的差异并使用正确的非阻塞API.

reactor实现的伪代码为:
```python
while True:
	timeout = time_until_next_timed_event()
	events = wait_for_events(timeout)
	events += timed_events_until(now())
	for event in events:
		event.process()
```

reactor的listenTCP()和connectTCP()方法会在reactor中注册回调函数. reactor.run()方法会启动事件循环. 一旦启动, reactor就会轮询并派发事件直到reactor.stop()方法调用

### Transport
transport代表网络两个终端之间的连接. transport描绘连接的细节: 比如TCP,UDP还是Unix Socket,连接端口等等. 

Tansport继承自ITransport接口, 有如下方法:
- write: 以非阻塞方式往connection写入数据
- writeSequence:往connection中写入string list.在面向线性的协议中是否有用.
- loseConnection: 输出未定的数据并关闭连接
- getPeer: 获取连接对端地址
- getHost: 类似getPeer, 但返回连接本端地址

### Protocol
protocol表示如何异步的处理网络事件. Twisted已经实现了很多应用协议,包括HTTP, Telnet, DNS, IMAP等等. Protocol实现IProtocol接口, 有如下方法:
- makeConnection: 创建传输两个端点的连接.
- connectionMode: 当连接建立时调用
- dataReceived: 当数据接收时调用
- connectionLost: 当连接关闭时调用

### ProtocolFactory
每个连接都会创建一个protocol对象并在连接回收时释放.也就是说持久化的配置信息不会保存在protocol中,而会保存在protocol.Factory或protocol.ClientFactory类中,通过buildProtocol()方法来给每个连接创建protocol

### 解耦Transport和Protocol
twisted实现的一个主要决策时完全解耦Transport和Protocol.解耦将会使不同的Protocol使用相同的Transport