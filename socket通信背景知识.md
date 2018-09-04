
客户-服务器背景知识
　　这里是个客户--服务器的世界。在网络上的所有东西都是在处理客户进程和服务器进程的交谈。举个telnet 的例子。当你用 telnet (客户)通过23号端口登陆到主机，主机上运行的一个程序(一般叫 telnetd，服务器)激活。 它处理这个连接，显示登陆界面，等等。

 

图2：客户机和服务器的关系

图 2 说明了客户和服务器之间的信息交换。 

注意，客户--服务器之间可以使用SOCK_STREAM、SOCK_DGRAM 或者其它(只要它们采用相同的)。一些很好的客户--服务器的例子有telnet/telnetd、 ftp/ftpd 和bootp/bootpd。每次你使用 ftp 的时候，在远端都有一个 ftpd 为你服务。 

一般，在服务端只有一个服务器，它采用 fork() 来处理多个客户的连 接。基本的程序是：服务器等待一个连接，接受(accept()) 连接，然后 fork() 一个子进程处理它。这是下一章我们的例子中会讲到的。

22、简单的服务器
　　这个服务器所做的全部工作是在流式连接上发送字符串 "Hello, World!/n"。你要测试这个程序的话，可以在一台机器上运行该程序，然后在另外一机器上登陆： 

　　 $ telnet remotehostname 3490 

remotehostname 是该程序运行的机器的名字。 

服务器代码： 

复制代码
 1 #include <stdio.h>
 2 #include <stdlib.h>
 3 #include <errno.h>
 4 #include <string.h>
 5 #include <sys/types.h>
 6 #include <netinet/in.h>
 7 #include <sys/socket.h>
 8 #include <sys/wait.h>
 9 #define MYPORT 3490  
10 #define BACKLOG 10  
11 
12 main() 
13 { 
14 　　  int sockfd, new_fd;  
15 　　  struct sockaddr_in my_addr;  
16 　　  struct sockaddr_in their_addr;  
17 　　  int sin_size;
18 　　  if ((sockfd = socket(AF_INET, SOCK_STREAM, 0)) == -1)
19 　　 { 
20 　　        perror("socket"); 
21 　　        exit(1); 
22 　　  }
23 　　 my_addr.sin_family = AF_INET;  
24 　　 my_addr.sin_port = htons(MYPORT);  
25 　　 my_addr.sin_addr.s_addr = INADDR_ANY;  
26 　　 bzero(&(my_addr.sin_zero),8);
27 　　 if (bind(sockfd, (struct sockaddr *)&my_addr, sizeof(struct sockaddr))== -1)
28 　　{ 
29 　　       perror("bind"); 
30 　　       exit(1); 
31 　　  } 
32 　　if (listen(sockfd, BACKLOG) == -1)
33 　　{ 
34 　　       perror("listen"); 
35 　　       exit(1); 
36 　　}
37 　　while(1) {  
38 　　  　sin_size = sizeof(struct sockaddr_in); 
39 　　　　if ((new_fd = accept(sockfd, (struct sockaddr *)&their_addr, &sin_size)) == -1)
40 　　　　{ 
41 　　      　　 perror("accept"); 
42 　　       　　continue; 
43 　　　　} 
44 　　　　printf("server: got connection from %s/n", / 
45 　　　　inet_ntoa(their_addr.sin_addr)); 
46 　　　　if (!fork())
47 　　　　{  
48 　　      　　if (send(new_fd, "Hello, world!/n", 14, 0) == -1) 
49 　　　　       　　perror("send"); 
50 　　      　　close(new_fd); 
51 　　      　　exit(0); 
52 　　  　　} 
53 　　　　close(new_fd);  
54 　　　　while(waitpid(-1,NULL,WNOHANG) > 0);  
55 　　} 
56 } 
复制代码
 

如果你很挑剔的话，一定不满意我所有的代码都在一个很大的main() 函数中。如果你不喜欢，可以划分得更细点。

你也可以用我们下一章中的程序得到服务器端发送的字符串。

23、简单的客户程序 
　　这个程序比服务器还简单。这个程序的所有工作是通过 3490 端口连接到命令行中指定的主机，然后得到服务器发送的字符串。 

客户代码: 

复制代码
 1 #include <stdio.h>
 2 #include <stdlib.h>
 3 #include <errno.h>
 4 #include <string.h>
 5 #include <sys/types.h>
 6 #include <netinet/in.h>
 7 #include <sys/socket.h>
 8 #include <sys/wait.h>
 9 
10 #define PORT 3490  
11 #define MAXDATASIZE 100  
12 
13 int main(int argc, char *argv[]) 
14 { 
15 　　  int sockfd, numbytes; 
16 　　  char buf[MAXDATASIZE]; 
17 　　  struct hostent *he; 
18 　　  struct sockaddr_in their_addr;  
19      if (argc != 2)
20      { 
21 　        Fprintf(stderr,"usage: client hostname/n"); 
22 　　      exit(1); 
23 　　  } 
24      if ((he=gethostbyname(argv[1])) == NULL)
25      {  
26           herror("gethostbyname"); 
27           exit(1); 
28      }
29      if ((sockfd = socket(AF_INET, SOCK_STREAM, 0)) == -1)
30      { 
31           perror("socket"); 
32           exit(1); 
33 　　  }
34       their_addr.sin_family = AF_INET;  
35 　    their_addr.sin_port = htons(PORT);  
36 　    their_addr.sin_addr = *((struct in_addr *)he->h_addr); 
37 　    bzero(&(their_addr.sin_zero),;  
38       if (connect(sockfd, (struct sockaddr *)&their_addr,sizeof(struct sockaddr)) == -1)
39       { 
40           perror("connect"); 
41           exit(1); 
42 　　  } 
43       if ((numbytes=recv(sockfd, buf, MAXDATASIZE, 0)) == -1)
44       { 
45           perror("recv"); 
46           exit(1); 
47 　　  } 
48       buf[numbytes] = '/0'; 
49       printf("Received: %s",buf); 
50       close(sockfd);  
51       return 0; 
52 　}                                                         
复制代码
注意，如果你在运行服务器之前运行客户程序，connect() 将返回 "Connection refused" 信息，这非常有用。

 

24、数据包Sockets 
我不想讲更多了，所以我给出代码 talker.c 和 listener.c。 

listener 在机器上等待在端口4590 来的数据包。talker 发送数据包到一定的机器，它包含用户在命令行输入的内容。 

这里就是 listener.c： 

复制代码
 1 #include <stdio.h>
 2 #include <stdlib.h>
 3 #include <errno.h>
 4 #include <string.h>
 5 #include <sys/types.h>
 6 #include <netinet/in.h>
 7 #include <sys/socket.h>
 8 #include <sys/wait.h>
 9 
10 #define MYPORT 4950  
11 #define MAXBUFLEN 100 
12 
13 void main() 
14 { 
15 　　  int sockfd; 
16 　　  struct sockaddr_in my_addr;  
17 　　  struct sockaddr_in their_addr;  
18 　　  int addr_len, numbytes; 
19 　　  char buf[MAXBUFLEN]; 
20      if ((sockfd = socket(AF_INET, SOCK_DGRAM, 0)) == -1)
21       { 
22           perror("socket"); 
23           exit(1); 
24 　　  } 
25      my_addr.sin_family = AF_INET;  
26 　　  my_addr.sin_port = htons(MYPORT);  
27 　　  my_addr.sin_addr.s_addr = INADDR_ANY;  
28 　　  bzero(&(my_addr.sin_zero),;  
29      if (bind(sockfd, (struct sockaddr *)&my_addr, sizeof(struct sockaddr))==-1) { 
30            perror("bind"); 
31            exit(1); 
32 　　  }
33       addr_len = sizeof(struct sockaddr); 
34 　　  if ((numbytes=recvfrom(sockfd, buf, MAXBUFLEN, 0, / 
35 　　  (struct sockaddr *)&their_addr, &addr_len)) == -1)
36       { 
37            perror("recvfrom"); 
38            exit(1); 
39 　　  } 
40      printf("got packet from %s/n",inet_ntoa(their_addr.sin_addr)); 
41 　　  printf("packet is %d bytes long/n",numbytes); 
42 　　  buf[numbytes] = '/0'; 
43 　　  printf("packet contains /"%s/"/n",buf); 
44     close(sockfd); 
45 } 
复制代码
注意在我们的调用 socket()，我们最后使用了 SOCK_DGRAM。同时， 没有必要去使用 listen() 或者 accept()。我们在使用无连接的数据报套接字！ 

下面是 talker.c： 

复制代码
 1 #include <stdio.h>
 2 #include <stdlib.h>
 3 #include <errno.h>
 4 #include <string.h>
 5 #include <sys/types.h>
 6 #include <netinet/in.h>
 7 #include <sys/socket.h>
 8 #include <sys/wait.h>
 9 #define MYPORT 4950  
10 
11 int main(int argc, char *argv[]) 
12 { 
13 　　  int sockfd; 
14 　　  struct sockaddr_in their_addr;  
15 　　  struct hostent *he; 
16 　　  int numbytes;
17       if (argc != 3)
18       { 
19            fprintf(stderr,"usage: talker hostname message/n"); 
20            exit(1); 
21 　　  }
22       if ((he=gethostbyname(argv[1])) == NULL)
23       {  
24           herror("gethostbyname"); 
25           exit(1); 
26 　　  }
27      if ((sockfd = socket(AF_INET, SOCK_DGRAM, 0)) == -1)
28      { 
29           perror("socket"); 
30           exit(1); 
31 　　 }
32      their_addr.sin_family = AF_INET;  
33 　　  their_addr.sin_port = htons(MYPORT);  
34 　　  their_addr.sin_addr = *((struct in_addr *)he->h_addr); 
35 　　  bzero(&(their_addr.sin_zero),8);  
36       if ((numbytes=sendto(sockfd, argv[2], strlen(argv[2]), 0, / 
37 　　  (struct sockaddr *)&their_addr, sizeof(struct sockaddr))) == -1)
38       { 
39           perror("sendto"); 
40           exit(1); 
41 　　  } 
42       printf("sent %d bytes to %s /n",numbytes,inet_ntoa(their_addr.sin_addr)); 
43       close(sockfd); 
44       return 0; 
45 }                  
复制代码
这就是所有的了。在一台机器上运行 listener，然后在另外一台机器上运行talker。观察它们的通讯！

除了一些我在上面提到的数据流套接字连接的小细节外，对于数据流套接字，我还得说一些，当一个讲话者呼叫connect()函数时并指定接受者的地址时，从这点可以看出，讲话者只能向connect()函数指定的地址发送和接受信息。因此，你不需要使用sendto()和recvfrom()，你完全可以用send() 和recv()代替。

25、阻塞 
　　阻塞，你也许早就听说了。"阻塞"是"sleep" 的科技行话。你可能注意到前面运行的listener程序，它在那里不停地运行，等待数据包的到来。实际在运行的是它调用 recvfrom()，然后没有数据，因此recvfrom() 说" 阻塞(block)"，直到数据的到来。

很多函数都利用阻塞。accept() 阻塞，所有的 recv*() 函数阻塞。它们之所以能这样做是因为它们被允许这样做。当你第一次调用 socket() 建立套接字描述符的时候，内核就将它设置为阻塞。如果你不想套接字阻塞， 你就要调用函数fcntl()： 

#include <unistd.h>

#include <fontl.h>

sockfd = socket(AF_INET, SOCK_STREAM, 0); 

fcntl(sockfd, F_SETFL, O_NONBLOCK); 

　　通过设置套接字为非阻塞，你能够有效地"询问"套接字以获得信息。如果你尝试着从一个非阻塞的套接字读信息并且没有任何数据，它不允许阻塞--它将返回 -1 并将errno 设置为 EWOULDBLOCK。 

但是一般说来，这种询问不是个好主意。如果你让你的程序在忙等状态查询套接字的数据，你将浪费大量的 CPU 时间。更好的解决之道是用下一章讲的select()去查询是否有数据要读进来。

26、select()--多路同步 I/O
　　虽然这个函数有点奇怪，但是它很有用。假设这样的情况：你是个服务器，你一边在不停地从连接上读数据，一边在侦听连接上的信息。 没问题，你可能会说，不就是一个 accept() 和两个 recv() 吗? 这么容易吗，朋友? 如果你在调用 accept() 的时候阻塞呢? 你怎么能够同时接受 recv() 数据? “用非阻塞的套接字啊！” 不行！你不想耗尽所有的 CPU 吧? 那么，该如何是好?

select() 让你可以同时监视多个套接字。如果你想知道的话，那么它就 会告诉你哪个套接字准备读，哪个又准备写，哪个套接字又发生了例外 (exception)。

闲话少说，下面是 select()：

#include <sys/time.h>

#include <sys/types.h>

#include <unistd.h>

int select(int numfds, fd_set *readfds, fd_set *writefds,fd_set 

*exceptfds, struct timeval *timeout);

这个函数监视一系列文件描述符，特别是 readfds、writefds 和exceptfds。如果你想知道你是否能够从标准输入和套接字描述符 sockfd 读入数据，你只要将文件描述符 0 和 sockfd 加入到集合readfds 中。参 数 numfds 应该等于最高的文件描述符的值加1。在这个例子中，你应该 设置该值为 sockfd+1。因为它一定大于标准输入的文件描述符 (0)。 当函数 select() 返回的时候，readfds 的值修改为反映你选择的哪个 文件描述符可以读。你可以用下面讲到的宏FD_ISSET()来测试。 在我们继续下去之前，让我来讲讲如何对这些集合进行操作。每个集 合类型都是fd_set。下面有一些宏来对这个类型进行操作： 

FD_ZERO(fd_set *set) - 清除一个文件描述符集合

FD_SET(int fd, fd_set *set) - 添加fd到集合 

FD_CLR(int fd, fd_set *set) - 从集合中移去fd 

FD_ISSET(int fd, fd_set *set) - 测试fd是否在集合中 

最后，是有点古怪的数据结构 struct timeval。有时你可不想永远等待 别人发送数据过来。也许什么事情都没有发生的时候你也想每隔96秒在终 端上打印字符串 "Still Going..."。这个数据结构允许你设定一个时间，如果 时间到了，而select() 还没有找到一个准备好的文件描述符，它将返回让 你继续处理。 

数据结构 struct timeval 是这样的： 

struct timeval

{ 

　　 int tv_sec;  

　　 int tv_usec;  

}; 

只要将 tv_sec 设置为你要等待的秒数，将 tv_usec 设置为你要等待 的微秒数就可以了。是的，是微秒而不是毫秒。1,000微秒等于1毫秒，1,000 毫秒等于1秒。也就是说，1秒等于1,000,000微秒。为什么用符号 "usec" 呢? 字母 "u" 很象希腊字母 Mu，而 Mu 表示 "微" 的意思。当然，函数 返回的时候 timeout 可能是剩余的时间，之所以是可能，是因为它依赖于 你的 Unix 操作系统。 

哈！我们现在有一个微秒级的定时器！别计算了，标准的 Unix 系统 的时间片是100毫秒，所以无论你如何设置你的数据结构 struct timeval， 你都要等待那么长的时间。 

还有一些有趣的事情：如果你设置数据结构 struct timeval 中的数据为0，select() 将立即超时，这样就可以有效地轮询集合中的所有的文件描述 符。如果你将参数 timeout 赋值为 NULL，那么将永远不会发生超时，即 一直等到第一个文件描述符就绪。最后，如果你不是很关心等待多长时间， 那么就把它赋为NULL 吧。 

下面的代码演示了在标准输入上等待 2.5 秒： 

复制代码
 1 #include <sys/time.h>
 2 #include <sys/types.h>
 3 #include <unistd.h>
 4 #define STDIN 0  
 5 
 6 void main() 
 7 { 
 8     struct timeval tv; 
 9     fd_set readfds; 
10     tv.tv_sec = 2; 
11     tv.tv_usec = 500000; 
12     FD_ZERO(&readfds); 
13     FD_SET(STDIN, &readfds); 
14     select(STDIN+1, &readfds, NULL, NULL, &tv); 
15     if (FD_ISSET(STDIN, &readfds)) 
16         printf("A key was pressed!/n"); 
17     else 
18         printf("Timed out./n"); 
19 }     
复制代码
 

如果你是在一个 line buffered 终端上，那么你敲的键应该是回车 (RETURN)，否则无论如何它都会超时。

现在，你可能回认为这就是在数据报套接字上等待数据的方式--你是对 的：它可能是。有些 Unix 系统可以按这种方式，而另外一些则不能。你 在尝试以前可能要先看看本系统的 man page 了。

最后一件关于 select() 的事情：如果你有一个正在侦听 (listen()) 的套 接字，你可以通过将该套接字的文件描述符加入到 readfds 集合中来看是 否有新的连接。

这就是我关于函数select() 要讲的所有的东西。