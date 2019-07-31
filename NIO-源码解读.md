`server`
```java
ServerSocketChannel channel = ServerSocketChannel.open();
channel.configureBlocking(false);
channel.socket().setReuseAddress(true);
channel.socket().bind(new InetSocketAddress(port));
Selector selector = Selector.open();
channel.register(selector, SelectionKey.OP_ACCEPT);
while (selector.isOpen()) {
  System.out.println("Server is running, port:" + channel.socket().getLocalPort());
  if (selector.select(TIMEOUT) == 0) {
    System.out.println("select timeout");
    continue;
  }
  Iterator<SelectionKey> it = selector.selectedKeys().iterator();
  while (it.hasNext()) {
    SelectionKey key = it.next();
    it.remove();
    if (!key.isValid()) {
      continue;
    }
    if (key.isAcceptable()) {
      accept(key);
    } else if (key.isReadable()) {
      read(key);
    }
  }
}
```
`client`
```java
SocketChannel channel = SocketChannel.open();
channel.configureBlocking(false);
boolean isSuccess = channel.connect(new InetSocketAddress(30008));
if (!isSuccess) {
  while (!channel.finishConnect()) {
    System.out.println("Client is connecting...");
  }
}
System.out.println("Client is connected.");

Selector selector = Selector.open();
channel.register(selector, SelectionKey.OP_WRITE);
while (selector.isOpen()) {
  System.out.println("client selector is open");
  selector.select();
  System.out.println("client selector select");
  Iterator<SelectionKey> it = selector.selectedKeys().iterator();
  while (it.hasNext()) {
    SelectionKey key = it.next();
    it.remove();
    if (!key.isValid()) {
      continue;
    }
    if (key.isWritable()) {
      write();
    }
  }
}
```
