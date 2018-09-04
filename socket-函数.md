## socket()函数 

我想我不能再不提这个了－下面我将讨论一下socket()系统调用。

下面是详细介绍：
```c++
#include <sys/types.h> 

#include <sys/socket.h> 

int socket(int domain, int type, int protocol); 
```

但是它们的参数是什么? 首先，domain 应该设置成"AF_INET"，就象上面的数据结构`struct sockaddr_in` 中一样。然后，参数 type 告诉内核是 `SOCK_STREAM`类型还是`SOCK_DGRAM` 类型。最后，把 `protocol` 设置为 "0"。(注意：有很多种domain、type，我不可能一一列出了，请看 socket() 的 man帮助。当然，还有一个"更好"的方式去得到 protocol。同时请查阅 getprotobyname() 的 man帮助。) 

**socket() 只是返回你以后在系统调用中可能用到的 socket 描述符**，或者在错误的时候返回-1。全局变量 errno 中将储存返回的错误值。(请参考 perror() 的man 帮助。) 