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

---
## bind()函数

　　一旦你有一个套接字，你可能要将套接字和机器上的一定的端口关联起来。(如果你想用listen()来侦听一定端口的数据，这是必要一步--MUD 告诉你说用命令 "telnet x.y.z 6969"。)如果你只想用 connect()，那么这个步骤没有必要。但是无论如何，请继续读下去。

这里是系统调用 bind() 的大概：

```c++
#include <sys/types.h>
#include <sys/socket.h>
int bind(int sockfd, struct sockaddr *my_addr, int addrlen); 
```

- sockfd 是调用socket 返回的文件描述符。
- my_addr 是指向数据结构struct sockaddr 的指针，它保存你的地址(即端口和 IP 地址) 信息。 
- addrlen 设置为sizeof(struct sockaddr)。 
- 返回值：成功返回0，失败返回-1
简单得很不是吗? 再看看例子： 
```c++
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>

#define MYPORT 3490 
void  main()
{
　　 int sockfd;
　　 struct sockaddr_in my_addr;
    sockfd = socket(AF_INET, SOCK_STREAM, 0);
　　 my_addr.sin_family = AF_INET;  
　　 my_addr.sin_port = htons(MYPORT);  
　　 my_addr.sin_addr.s_addr = inet_addr("132.241.5.10"); 
　　 bzero(&(my_addr.sin_zero),8);   
　　 bind(sockfd, (struct sockaddr *)&my_addr, sizeof(struct sockaddr));
}
```

这里也有要注意的几件事情。
- my_addr.sin_port 是网络字节顺序，my_addr.sin_addr.s_addr 也是的。
- 另外要注意到的事情是因系统的不同， 包含的头文件也不尽相同，请查阅本地的 man 帮助文件。
- 在 bind() 主题中最后要说的话是，**在处理自己的 IP 地址和/或端口的时候，有些工作是可以自动处理的**。

```c++
my_addr.sin_port = 0;  
my_addr.sin_addr.s_addr = INADDR_ANY;  
```

通过将0赋给 my_addr.sin_port，你告诉 bind() 自己选择合适的端 口。同样，将my_addr.sin_addr.s_addr 设置为 INADDR_ANY，你告诉它自动填上它所运行的机器的 IP 地址。

如果你一向小心谨慎，那么你可能注意到我没有将 INADDR_ANY 转换为网络字节顺序！这是因为我知道内部的东西：INADDR_ANY 实际上就是 0！即使你改变字节的顺序，0依然是0。但是完美主义者说应该处处一 致，INADDR_ANY或许是12呢？你的代码就不能工作了，那么就看下面的代码：
```c++
my_addr.sin_port = htons(0);  
my_addr.sin_addr.s_addr = htonl(INADDR_ANY); 
```

你或许不相信，上面的代码将可以随便移植。我只是想指出，既然你所遇到的程序不会都运行使用htonl的INADDR_ANY。

bind() 在错误的时候依然是返回-1，并且设置全局错误变量errno。 

在你调用 bind() 的时候，你要小心的另一件事情是：**不要采用小于 1024的端口号。所有小于1024的端口号都被系统保留**！你可以选择从1024 到65535的端口(如果它们没有被别的程序使用的话)。

你要注意的另外一件小事是：有时候你根本不需要调用它。如果你使用connect()来和远程机器进行通讯，你不需要关心你的本地端口号(就象你在使用telnet 的时候)，你只要简单的调用 connect() 就可以了，它会检查套接字是否绑定端口，如果没有，它会自己绑定一个没有使用的本地端口。

---



## connect()程序

现在我们假设你是个 telnet 程序。你的用户命令你得到套接字的文件描述符。你听从命令调用了socket()。下一步，你的用户告诉你通过端口23(标准telnet 端口)连接到"132.241.5.10"。你该怎么做呢? 幸运的是，你正在阅读connect()--**如何连接到远程主机这一章**。你可不想让你的用户失望。 

connect() 系统调用是这样的： 
```c++
#include <sys/types.h> 
#include <sys/socket.h>
int connect(int sockfd, struct sockaddr *serv_addr, int addrlen); 
 ```

- sockfd 是系统调用socket() 返回的套接字文件描述符。
- serv_addr 是保存着目的地端口和 IP 地址的数据结构 struct sockaddr。
- addrlen 设置 为sizeof(struct sockaddr)。 

想知道得更多吗？让我们来看个例子： 
```c++
#include <string.h> 
#include <sys/types.h> 
#include <sys/socket.h> 
#define DEST_IP "132.241.5.10" 
#define DEST_PORT 23 
main() 
{ 

　　int sockfd; 
　　struct sockaddr_in dest_addr;  
　　sockfd = socket(AF_INET, SOCK_STREAM, 0);  
　　dest_addr.sin_family = AF_INET;  
　　dest_addr.sin_port = htons(DEST_PORT);  
　　dest_addr.sin_addr.s_addr = inet_addr(DEST_IP); 
　　bzero(&(dest_addr.sin_zero),8);  
   connect(sockfd, (struct sockaddr *)&dest_addr, sizeof(struct sockaddr));
} 
```
再一次，你应该检查 connect() 的返回值--它在错误的时候返回-1，并设置全局错误变量 errno。 

同时，你可能看到，我没有调用 bind()。因为我不在乎本地的端口号。 我只关心我要去那。内核将为我选择一个合适的端口号，而我们所连接的地方也自动地获得这些信息。一切都不用担心。 

---

## listen()函数
是换换内容得时候了。假如你不希望与远程的一个地址相连，或者说，仅仅是将它踢开，那你就需要等待接入请求并且用各种方法处理它们。处理过程分两步：首先，你听--listen()，然后，你接受--accept() (请看下面的内容)。

除了要一点解释外，系统调用 listen 也相当简单。

int listen(int sockfd, int backlog); 

- sockfd 是调用socket() 返回的套接字文件描述符。
- backlog 是在进入队列中允许的连接数目。什么意思呢? 进入的连接是在队列中一直等待直到你接受(accept() 请看下面的文章)连接。它们的数目限制于队列的允许。大多数系统的允许数目是20，你也可以设置为5到10。

和别的函数一样，在发生错误的时候返回-1，并设置全局错误变量errno。

你可能想象到了，在你调用 listen() 前你或者要调用bind()或者让内核随便选择一个端口。**如果你想侦听进入的连接，那么系统调用的顺序可能是这样的**： 
```c++
socket(); 
bind(); 
listen();  
```

因为它相当的明了，我将在这里不给出例子了。(在 accept() 那一章的 代码将更加完全。)真正麻烦的部分在 accept()。 


---

## accept()函数

准备好了，系统调用 accept() 会有点古怪的地方的！

你可以想象发生这样的事情：有人从很远的地方通过一个你在侦听 (listen()) 的端口连接(connect()) 到你的机器。它的连接将加入到等待接受 (accept()) 的队列中。你调用 accept() 告诉它你有空闲的连接。它将返回一个新的套接字文件描述符！**这样你就有两个套接字了，原来的一个还在侦听你的那个端口， 新的在准备发送 (send()) 和接收 ( recv()) 数据。这就是这个过程**！

函数是这样定义的： 

```
头文件：#include <sys/types.h>   #include <sys/socket.h>

定义函数：int accept(int s, struct sockaddr * addr, int * addrlen);

函数说明：
- accept()用来接受参数s 的socket 连线. 参数s 的socket 必需先经bind()、listen()函数处理过, 当有连线进来时accept()会返回一个新的socket 处理代码, 往后的数据传送与读取就是经由新的socket处理, 而原来参数s 的socket 能继续使用accept()来接受新的连线要求. 连线成功时.
- 参数addr 所指的结构会被系统填入远程主机的地址数据, 
- 参数addrlen 为scokaddr 的结构长度. 关于机构sockaddr 的定义请参考bind().

- 返回值：成功则返回新的socket 处理代码, 失败返回-1, 错误原因存于errno 中.

错误代码：
1、EBADF 参数s 非合法socket 处理代码.
2、EFAULT 参数addr 指针指向无法存取的内存空间.
3、ENOTSOCK 参数s 为一文件描述词, 非socket.
4、EOPNOTSUPP 指定的socket 并非SOCK_STREAM.
5、EPERM 防火墙拒绝此连线.
6、ENOBUFS 系统的缓冲内存不足.
7、ENOMEM 核心内存不足.


现在是你应该熟悉的代码片段。 
```c++
#include <string.h>
#include <sys/socket.h>
#include <sys/types.h>

#define MYPORT 3490  
#define BACKLOG 10  
main()  
{ 
　　     int sockfd, new_fd;  
　　     struct sockaddr_in my_addr;  
　　     struct sockaddr_in their_addr;  
　　     int sin_size; 
　　　  sockfd = socket(AF_INET, SOCK_STREAM, 0);  
　　     my_addr.sin_family = AF_INET;  
　　     my_addr.sin_port = htons(MYPORT);  
　　     my_addr.sin_addr.s_addr = INADDR_ANY;  

　　     bzero(&(my_addr.sin_zero),8);  

　　     bind(sockfd, (struct sockaddr *)&my_addr, sizeof(struct sockaddr)); 

           listen(sockfd, BACKLOG); 

           sin_size = sizeof(struct sockaddr_in); 

　　     new_fd = accept(sockfd, &their_addr, &sin_size); 

}
```

注意，在系统调用 send() 和 recv() 中你应该使用新的套接字描述符 new_fd。如果你只想让一个连接进来，那么你可以使用 close() 去关闭原 来的文件描述符sockfd 来避免同一个端口更多的连接。 

---


## send() and recv()函数

这两个函数用于流式套接字或者数据报套接字的通讯。如果你喜欢使用无连接的数据报套接字，你应该看一看下面关于sendto() 和recvfrom() 的章节。

send() 是这样的：

```c++
int send(int sockfd, const void *msg, int len, int flags); 
```
- sockfd 是你想发送数据的套接字描述符(或者是调用 socket() 或者是accept()返回的。)
- msg 是指向你想发送的数据的指针。
- len 是数据的长度。 
- 把 flags 设置为 0 就可以了。(详细的资料请看send() 的 man page)。 

这里是一些可能的例子：
```c++
char *msg = "Beej was here!"; 
int len, bytes_sent;
len = strlen(msg);
bytes_sent = send(sockfd, msg, len, 0); 
```

send() 返回实际发送的数据的字节数--它可能小于你要求发送的数目！ 注意，有时候你告诉它要发送一堆数据可是它不能处理成功。它只是发送它可能发送的数据，然后希望你能够发送其它的数据。记住，如果 send() 返回的数据和 len不匹配，你就应该发送其它的数据。但是这里也 有个好消息：如果你要发送的包很小(小于大约 1K)，它可能处理让数据一 次发送完。最后要说得就是，它在错误的时候返回-1，并设置 errno。

recv() 函数很相似：

```c++
int recv(int sockfd, void *buf, int len, unsigned int flags);
```
- sockfd 是要读的套接字描述符。
- buf 是要读的信息的缓冲。
- len 是缓 冲的最大长度。
- flags 可以设置为0。(请参考recv() 的 man page。) recv() 返回实际读入缓冲的数据的字节数。或者在错误的时候返回-1， 同时设置 errno。

很简单，不是吗? 你现在可以在流式套接字上发送数据和接收数据了。 你现在是Unix 网络程序员了！

---

## sendto() 和 recvfrom()函数

“这很不错啊”，你说，“但是你还没有讲无连接数据报套接字呢？” 没问题，现在我们开始这个内容。

既然数据报套接字不是连接到远程主机的，那么在我们发送一个包之 前需要什么信息呢? 不错，是目标地址！看看下面的：

int sendto(int sockfd, const void *msg, int len, unsigned int flags, const struct sockaddr *to, int tolen); 

你已经看到了，除了另外的两个信息外，其余的和函数 send() 是一样 的。 to是个指向数据结构 struct sockaddr 的指针，它包含了目的地的 IP 地址和端口信息。tolen 可以简单地设置为 sizeof(struct sockaddr)。 和函数 send()类似，sendto() 返回实际发送的字节数(它也可能小于你想要发送的字节数！)，或者在错误的时候返回 -1。

相似的还有函数 recv() 和 recvfrom()。recvfrom() 的定义是这样的：

int recvfrom(int sockfd, void *buf, int len, unsigned int flags, struct sockaddr *from, int *fromlen);

又一次，除了两个增加的参数外，这个函数和 recv() 也是一样的。from 是一个指向局部数据结构 struct sockaddr 的指针，它的内容是源机器的 IP 地址和端口信息。fromlen 是个 int 型的局部指针，它的初始值为 sizeof(struct sockaddr)。函数调用返回后，fromlen 保存着实际储存在 from 中的地址的长度。

recvfrom() 返回收到的字节长度，或者在发生错误后返回 -1。

记住，如果你用 connect() 连接一个数据报套接字（即UDP（SOCK_DGRAM），非TCP（SOCK_STREAM）），你可以简单的调用 send()和 recv() 来满足你的要求。这个时候依然是数据报套接字，依然使用 UDP，系统套接字接口会为你自动加上了目标和源的信息。

---

## close()和shutdown()函数

你已经整天都在发送 (send()) 和接收 (recv()) 数据了，现在你准备关闭你的套接字描述符了。这很简单，你可以使用一般的 Unix 文件描述符 的close() 函数：

close(sockfd);

它将防止套接字上更多的数据的读写。任何在另一端读写套接字的企图都将返回错误信息。

如果你想在如何关闭套接字上有多一点的控制，你可以使用函数 shutdown()。它允许你将一定方向上的通讯或者双向的通讯(就象close()一 样)关闭，你可以使用：

int shutdown(int sockfd, int how); 

sockfd 是你想要关闭的套接字文件描述复。how 的值是下面的其中之 一：

0 - 不允许接受

1 - 不允许发送

2 - 不允许发送和接受(和close() 一样)

shutdown() 成功时返回 0，失败时返回 -1(同时设置 errno。) 如果在无连接的数据报套接字中使用shutdown()，那么只不过是让 send() 和 recv() 不能使用(记住你在数据报套接字中使用了 connect 后 是可以使用它们的)。

---

## getpeername()函数
这个函数太简单了。

它太简单了，以至我都不想单列一章。但是我还是这样做了。
函数getpeername() 告诉你在连接的流式套接字上谁在另外一边。函数是这样的：

```c++
#include <sys/socket.h>
int getpeername(int sockfd, struct sockaddr *addr, int *addrlen);
```
- sockfd 是连接的流式套接字的描述符。
- addr 是一个指向结构 struct sockaddr (或者是 struct sockaddr_in) 的指针，它保存着连接的另一边的信息。
- addrlen 是一个 int 型的指针，它初始化为sizeof(struct sockaddr)。 函数在错误的时候返回 -1，设置相应的 errno。

一旦你获得它们的地址，你可以使用 inet_ntoa() 或者 gethostbyaddr() 来打印或者获得更多的信息。但是你不能得到它的帐号。(如果它运行着愚蠢的守护进程，这是可能的，但是它的讨论已经超出了本文的范围，请参 考RFC-1413 以获得更多的信息。) 

---

## gethostname()函数

甚至比 getpeername() 还简单的函数是 gethostname()。它返回你程序所运行的机器的主机名字。然后你可以使用 gethostbyname() 以获得你的机器的IP 地址。

下面是定义：

#include <unistd.h>

int gethostname(char *hostname, size_t size);

参数很简单：
- hostname 是一个字符数组指针，它将在函数返回时保存主机名。
- size是hostname 数组的字节长度。

函数调用成功时返回 0，失败时返回 -1，并设置errno。

---

## 域名服务（DNS）

如果你不知道 DNS 的意思，那么我告诉你，它代表域名服务(Domain Name Service)。它主要的功能是：你给它一个容易记忆的某站点的地址， 它给你 IP地址(然后你就可以使用 bind(), connect(), sendto() 或者其它 函数) 。当一个人输入：

$ telnet whitehouse.gov 

telnet 能知道它将连接(connect()) 到 "198.137.240.100"。 

但是这是如何工作的呢? 你可以调用函数 gethostbyname()： 

#include <netdb.h>

struct hostent *gethostbyname(const char *name); 

很明白的是，它返回一个指向 struct hostent 的指针。这个数据结构 是这样的：
```c++
struct hostent
{
　　 char *h_name;
　　 char **h_aliases;
　　 int h_addrtype;
　　 int h_length;
　　 char **h_addr_list;
};
#define h_addr h_addr_list[0] 
```
这里是这个数据结构的详细资料： 

struct hostent: 
- h_name - 地址的正式名称。
- h_aliases - 空字节-地址的预备名称的指针。
- h_addrtype -地址类型; 通常是AF_INET。 
- h_length - 地址的比特长度。
- h_addr_list - 零字节-主机网络地址指针。网络字节顺序。
- h_addr - h_addr_list中的第一地址。

gethostbyname() 成功时返回一个指向结构体 hostent 的指针，或者 是个空(NULL) 指针。(但是和以前不同，不设置errno，h_errno 设置错 误信息。请看下面的 herror()。) 

但是如何使用呢? 有时候（我们可以从电脑手册中发现），向读者灌输信息是不够的。这个函数可不象它看上去那么难用。

这里是个例子：
```c++
#include <stdio.h>
#include <stdlib.h>
#include <errno.h>
#include <netdb.h>
#include <sys/types.h>
#include <netinet/in.h>

int main(int argc, char *argv[])
{
struct hostent *h;
if (argc != 2)
{
fprintf(stderr,"usage: getip address/n");
exit(1);
}

if ((h=gethostbyname(argv[1])) == NULL)
{
herror("gethostbyname");
exit(1);
}

printf("Host name : %s/n", h->h_name);
printf("IP Address : %s/n",inet_ntoa(*((struct in_addr *)h->h_addr)));
return 0;
}
```

在使用 gethostbyname() 的时候，你不能用 perror() 打印错误信息 (因为errno 没有使用)，你应该调用 herror()。

相当简单，你只是传递一个保存机器名的字符串(例如 "whitehouse.gov") 给gethostbyname()，然后从返回的数据结构 struct hostent 中获取信息。 

唯一也许让人不解的是输出 IP 地址信息。h->h_addr 是一个 char *， 但是inet_ntoa() 需要的是 struct in_addr。因此，我转换 
h->h_addr 成 struct in_addr *，然后得到数据。
