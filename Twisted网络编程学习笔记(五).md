## Threads and Subprocesses

### Thread
有时候, 你在Twisted的事件循环中必须要处理阻塞的API, 你就可以使用Twisted的线程了

- callInThread: 在线程中处理阻塞函数
- deferToThread: 在线程中处理阻塞函数, 并返回一个Deferred

```python
import time

from twisted.internet import reactor, threads
from twisted.internet.task import LoopingCall

def blockingApiCall(arg):
    time.sleep(1)
    return arg

def nonblockingCall(arg):
    print(arg)

def printResult(result):
    print(result)

def finish():
    reactor.stop()

d = threads.deferToThread(blockingApiCall, "Goose")
d.addCallback(printResult)

LoopingCall(nonblockingCall, "Duck").start(.25)

reactor.callLater(2, finish)	#如果设置为0.5, Goose不会被输出
reactor.run()

#输出
Duck
Duck
Duck
Duck
Goose
Duck
Duck
Duck
Duck
Duck

```

Twisted还提供了一些其他的线程操作函数:
- callFromThread: 从reactor线程之外的其他线程执行函数. 一般用于:
	- 数据写出或传输到其他线程
	- 从其他线程进行日志记录
	- 从其他线程停止reactor

- callMultipleInThread: 在同一个线程执行一串函数
- blockingCallFromThread: 在reactor线程执行给定函数, 阻塞直到函数被执行完成. 

### subprocess

## Testing
由于Twisted程序是事件驱动的且使用Deferred来处理事件, 因此不能仅仅使用标准的unittest模块. Twisted对此提供了扩展:Trial模块

```python
from twisted.trial import unittest

class MyFirstTestCase(unittest.TestCase):
    def test_something(self):
        self.assertTrue(True)

#执行
trial ex1-test_foo.py 
#结果
ex1-test_foo
  MyFirstTestCase
    test_something ...                                                     [OK]

-------------------------------------------------------------------------------
Ran 1 tests in 0.015s
```

### 协议测试
```python
# echo.py
from twisted.internet import protocol, reactor

class Echo(protocol.Protocol):
    def dataReceived(self, data):
        self.transport.write(data)

class EchoFactory(protocol.Factory):
    def buildProtocol(self, addr):
        return Echo()

# test_echo.py
from twisted.test import proto_helpers
from twisted.trial import unittest

from echo import EchoFactory

class EchoServerTestCase(unittest.TestCase):
    def test_echo(self):
        factory = EchoFactory()
        self.proto = factory.buildProtocol(("localhost", 0))
        self.transport = proto_helpers.StringTransport()

        self.proto.makeConnection(self.transport)
        self.proto.dataReceived("test\r\n".encode())
        self.assertEqual(self.transport.value(), "test\r\n".encode())

# 测试
trial ./ex3-test_echo.py
# 输出
ex3-test_echo
  EchoServerTestCase
    test_echo ...                                                          [OK]

-------------------------------------------------------------------------------
Ran 1 tests in 0.002s
```

### Deferred测试
```python
from twisted.internet.defer import Deferred
from twisted.internet import reactor
from twisted.trial import unittest

class DeferredTestCase(unittest.TestCase):
    def slowFunction(self):
        d = Deferred()
        reactor.callLater(1, d.callback, ("foo"))
        return d

    def test_slowFunction(self):
        def cb(result):
            self.assertEqual(result, "foo")

        d = self.slowFunction()
        d.addCallback(cb)

```



