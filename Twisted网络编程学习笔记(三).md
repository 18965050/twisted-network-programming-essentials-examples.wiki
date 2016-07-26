## Web Server
本章将使用一些twisted中的高阶协议. twisted.web包

## Web Client

## Deploying Twisted Applications

### Twisted应用结构
- Services: 一个服务是实现了IService接口,并且可以被启动和停止. Twisted已经实现的服务包括TCP, FTP, HTTP, SSH, DNS,和许多其他的协议. 许多服务可被注册到同一个应用中. 
	IService接口方法包括:
	- startService: 启动服务. 比如加载配置文件信息, 建立数据库连接, 端口监听等等
	- stopService: 关闭服务.

- Applications: 应用是顶层的容器, 包含内部部署的一个或多个服务

- TAC文件: 当编写Twisted程序时,开发者写代码来启动或停止reactor.在Twisted应用中, 协议的实现在模块中, 使用这些协议的服务被注册成Twisted Application Configuration(TAC)文件,reactor和配置由外部工具管理

- twistd: twistd是个跨平台用于部署twisted应用的工具. 它运行TAC文件并处理应用的启动和停止. 
	```python
	twistd -y echo.tac
	```
	
	**注: (1)在python3中, 这种方式会报错, 需要添加-n/--nodaemon参数; (2)windows下运行不了twistd命令**

- plugins: 对于基于TAC文件启动另一种应用形式是使用插件系统. 使用方式为:
	![twistd plugin方式](attachment/img/3/twistd-plugins.png)
	
	并编写IPlugin,IServiceMaker的实现类. 

## Logging
Twisted有自己的日志系统. 日志系统能很好的和Twisted特性(比如Failure)一起工作, 也能兼容标准库中的日志工具
```python
from twisted.internet import protocol, reactor
from twisted.python import log
import sys

class Echo(protocol.Protocol):
    def dataReceived(self, data):
        log.msg(data)
        self.transport.write(data)

class EchoFactory(protocol.Factory):
    def buildProtocol(self, addr):
        return Echo()

# log.startLogging(open('echo.log', 'w'))
log.startLogging(sys.stdout)
reactor.listenTCP(8000, EchoFactory())
reactor.run()

```

Twisted有一些方便的类用于日志文件的管理. 一个例子是twisted.python.logfile.LogFile,其能够手动的控制轮转或自动的根据日志大小自动轮转
```python
from twisted.python import log
from twisted.python import logfile

# Log to /tmp/test.log ... test.log.N, rotating every 100 bytes.
f = logfile.LogFile("test.log", "/tmp", rotateLength=100)
log.startLogging(f)

log.msg("First message")

# rotate manually
f.rotate()

for i in range(5):
    log.msg("Test message", i)

log.msg("Last message")

```

### twistd logging
twistd应用默认会使用Twisted的日志系统. 如果后台运行, 会打印到twistd.log日志文件中. 

twistd内置的日志可通过命令行参数自定义: `--logfile`用于指定日志文件, `-`用于使用stdout, `--syslog`用于将日志输出到syslog中

如果要自定义Logging, 需要实现LogObserver类

### 总结
- 使用log.startLogging来启动日志记录到文件, 要么直接使用, 要么通过一个很方便的类, 比如DailyLogFile
- 通过log.msg或log.err来进行日志记录. 默认情况下, log.startLogging方法也会重定向stdout和stderr到日志文件. 
- 使用Use log.addObserver来注册自定义loggers
- 当自定义log boservers时, 千万不要阻塞事件循环. 如果要在多线程环境中使用的话, observer要注意线程安全. 
- twistd 应用具有自动日志记录功能. 可通过`--logfile, --syslog, 和 --logger`参数修改日志配置

## Database
由于Twisted中, 事件循环处理是不能阻塞的. 而标准库中的dbapi接口都是阻塞API接口, 因此Twisted提供了twisted.enterprise.adbapi模块作为DB-API2.0接口的非阻塞实现. 

**注:twisted.enterprise目前并非是Twisted官方的模块, 据说在16.4版本中会被添加进来. **

从阻塞到非阻塞的dbapi的转换是非常直接的: 使用adbapi.ConnectionPool来管理线程池的连接而不是创建独立的连接. 当你有个数据库游标时, 使用dbpool.runQuery而不是阻塞的execute和fetchall方法来查询结果. 

```python
from twisted.internet import reactor
from twisted.enterprise import adbapi

dbpool = adbapi.ConnectionPool("sqlite3", "users.db")

def getName(email):
    return dbpool.runQuery("SELECT name FROM users WHERE email = ?",
                           (email,))

def printResults(results):
    for elt in results:
        print((elt[0]))

def finish():
    dbpool.close()
    reactor.stop()

d = getName("jane@foo.com")
d.addCallback(printResults)

reactor.callLater(1, finish)
reactor.run()

```