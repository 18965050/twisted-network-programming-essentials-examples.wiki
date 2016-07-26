## Authentication

Twisted有个协议独立的, 插件式的,异步认证系统:Cred. 它可被添加到Twisted的各种认证服务中. 另外, Twisted还有很多公共的认证机制. 

### Cred组件
- Credentials: 用于确认用户认证的信息. 一般指用户名/密码等等. 实现twisted.cred.credentials.ICredentials接口

- Avatar: 服务器上表示用户可访问的动作或数据的业务逻辑对象. 比如, 如果是邮件服务器, 则为收件箱; 如果是web服务器, 则为一个访问资源.

- Avatar ID:  校验器对于用户访问Avatar进行身份校验返回的字符串标识符. 通常为一个用户名, 但可可以是唯一的标识符. 比如“Joe Smith”, “joe@localhost”, and “user926344”.

- Credential checker: credential的校验器. 如果校验成功, 返回Avatar ID. 其也支持匿名访问,返回twisted.cred.checkers.ANONYMOUS. 实现了twisted.cred.checker.ICredentialsCheck接口

- Realm: 一个应用中支持访问所有Avatar的对象. Realm 包含一个Avatar ID用于确认用户,以及返回用户需要访问的Avatar对象. 一个Realm支持多种类型的avatar. 运行不同的用户访问不同的资源. Realm对象实现了 twisted.cred.portal.IRealm 接口.

- Portal: portal协调中Cred各个组件之间的交互. 其不能被继承.


```python
from zope.interface import implements, Interface, implementer

from twisted.cred import checkers, credentials, portal
from twisted.internet import protocol, reactor
from twisted.protocols import basic

class IProtocolAvatar(Interface):
    def logout():
        """
        Clean up per-login resources allocated to this avatar.
        """

@implementer(IProtocolAvatar)
class EchoAvatar(object):
    # implements(IProtocolAvatar)

    def logout(self):
        pass

class Echo(basic.LineReceiver):
    portal = None
    avatar = None
    logout = None

    def connectionLost(self, reason):
        if self.logout:
            self.logout()
            self.avatar = None
            self.logout = None

    def lineReceived(self, line):
        if not self.avatar:
            username, password = line.decode().strip().split(" ")
            self.tryLogin(username, password)
        else:
            self.sendLine(line)

    def tryLogin(self, username, password):
        self.portal.login(credentials.UsernamePassword(username,
                                                       password),
                          None,
                          IProtocolAvatar).addCallbacks(self._cbLogin,
                                                        self._ebLogin)

    def _cbLogin(self, xxx_todo_changeme):
        (interface, avatar, logout) = xxx_todo_changeme
        self.avatar = avatar
        self.logout = logout
        self.sendLine(b"Login successful, please proceed.")

    def _ebLogin(self, failure):
        self.sendLine(b"Login denied, goodbye.")
        self.transport.loseConnection()

class EchoFactory(protocol.Factory):
    def __init__(self, portal):
        self.portal = portal

    def buildProtocol(self, addr):
        proto = Echo()
        proto.portal = self.portal
        return proto

@implementer(portal.IRealm)
class Realm(object):
    # implements(portal.IRealm)

    def requestAvatar(self, avatarId, mind, *interfaces):
        if IProtocolAvatar in interfaces:
            avatar = EchoAvatar()
            return IProtocolAvatar, avatar, avatar.logout
        raise NotImplementedError(
            "This realm only supports the IProtocolAvatar interface.")

realm = Realm()
myPortal = portal.Portal(realm)
checker = checkers.InMemoryUsernamePasswordDatabaseDontUse()
checker.addUser("user", "pass")
myPortal.registerChecker(checker)

reactor.listenTCP(8000, EchoFactory(myPortal))
reactor.run()
``` 

![认证过程](attachment/img/4/authentication-process.png)

