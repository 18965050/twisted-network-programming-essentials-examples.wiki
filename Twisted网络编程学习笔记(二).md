## Writing Asynchronous Code with Deferreds

### Deferred结构
一个Deferred有两个callback链. 一个对应成功, 另一个对应失败. 初始的时候, 这两个链都是空的. 你可以成对的添加成功和失败callback到deferred中. 当异步结果到来时, Deferred会依据添加到链中的callback进行触发
![Deferred-Chain](attachment/img/2/deferred-chain.png)

```python
from twisted.internet.defer import Deferred

def myCallback(result):
    print(result)

d = Deferred()
d.addCallback(myCallback)
d.callback("Triggering callback.")
```

```python
from twisted.internet.defer import Deferred

def myErrback(failure):
    print(failure)

d = Deferred()
d.addErrback(myErrback)		#同时添加了一个pass-through callback
d.errback(ValueError("Triggering errback."))
```

```python
from twisted.internet.defer import Deferred

def addBold(result):
    return "<b>%s</b>" % (result,)

def addItalic(result):
    return "<i>%s</i>" % (result,)

def printHTML(result):
    print(result)

d = Deferred()
d.addCallback(addBold)		#同时添加了一个pass-througherrback
d.addCallback(addItalic)
d.addCallback(printHTML)
d.callback("Hello World")

#输出
<i><b>Hello World</b></i>
```

### callback链和在reactor中使用
- addCallbacks: 同时添加callback到callback链, errback到errback链, 且在同一层
- addCallback: 添加callback到callback链, 同时添加一个pass-through errback到errback链
- addErrback: 添加errback到errback链, 同时添加一个pass-through callback到callback链

![添加callback和errback](attachment/img/2/addcallback-adderrback.png)

### 总结
- 一个Deferred由callback()或errback()方法触发
- 一个Deferred只能被触发一次, 再次触发会抛出AlreadyCalledError
- 在N层callback或errback抛出的异常将会被N+1层的errback处理; 同理, 在N层callback或errback返回的成功结果将会被N+1层的callback处理
- Deferred链中一个callback返回的结果将作为下一个callback的第一个参数. 这允许我们链式的处理结果,因此在callback函数中不要忘记返回结果
- 如果传入errback并不是一个Failure(比如可能是个异常), 它会被包装成一个Failure.