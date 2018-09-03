
本月工作主要是学习Caniolib项目，该项目主要完成的功能有主从站数据驱动模块`canopen_socket`、机器人手持盒驱动模块`canopen_mcp`，以及这两个模块的监控。

## caniolib工程结构
整个工程主要分成了四个部分，分别是：
- Canopen协议类，主要完成Canopen对象字典的定义与处理；
- CanopenMag类，主要完成对Canopen对象的管理；
- CoDriver类，主要完成Can_Mcp和Can_Socket两种通讯的驱动；
- PLC库类，主要完成PLC IO接口的驱动以及对通讯的监控功能。


## 数据搬运与内存

### 数据搬运综述
在整个Canopen应用当中，总共有四种共享内存区，分别是pI_IO, pO_IO, SHM_STA_MCP, SHM_STA_SOCKET。

在PLC中我们能够根据地址去读取数据和写数据，数据之所以能够存在于相关地址上和从地址上将数据送出去，就是因为PLC的IO驱动帮我们在PLC内核与“外设”之间搬运了数据。

在该项目中，pI_IO, pO_IO分别用于Canio驱动当中的PLC输入信号和输出信号。

数据从主站PLC的输出端，到从站的输入端，经历了四个环节：p1, m_pO_IO, m_pI_IO, p0。

- 拿主站的输出数据来说，PLC输出端O对应着一个数据结构p1，这里面包含了所有输出数据的信息，而且这个数据结构是根据PLC输出端的类型和数目由系统”自动定义”的。PLC输出驱动的作用就是，将p1当中的数据，解析后搬运到共享内存m_pO_IO当中。

- Canopen总线的作用就是，将m_pO_IO中的数据由主站搬运到从站的canopen输入数据结构m_pI_IO当中。

- 从站PLC输入驱动的作用就是，将canopen搬运来的m_pI_IO当中的数据，解析到与PLC输入端I对应的数据结构p0当中。

### 数据监控综述

在PLC当中之所以能够调用监控库对两个模块的节点进行数据监控，就是因为有SHM_STA_MCP, SHM_STA_SOCKET的缘故。前者用于在PLC当中监控can节点状态时的状态共享缓存，后者用于在PLC当中监控主从节点时的状态共享缓存。

为了完成在PLC当中对Can节点或者主从节点Socket通信状态的监控，做了如下工作：
1. 构建了一个StaMem类，用来抽象“共享状态缓存区”，完成相关内存的建立、节点状态信息的写入与清除。
2. 在此基础上，分别派生了两个具体的类：StaMem_Mcp, StaMem_Socket来分别“打开”和“关闭”监控这两类节点所 需要的共享内存空间。而这两处内存的分配是在Co_Mag派生类中完成的。
*需要注意的是，在IoMem这个类当中完成了对PLC驱动接口IO共享内存的“打开”和“关闭”。但对于这两块的内存分配是在PLC库Canio类中完成的*

具体而言，
**CanopenSocket模块刷新输出数据的过程：**

1. 将pOSigShMemory（PLC的输出）中的数据，按着OD结构，映射到ODE_Write_Signal_Output当中；

2. 将ODE_Write_Signal_Output[i]当中的8字节数据，映射到CO_TPDO(i)当中；

3. 将CO_TPDO(i)当中的8字节数据，按着TPDO报文进行组包，放到发送缓冲区Send_Buf当中，进行发送。


**CanopenSocket模块刷新输入数据的过程：**
1. 在CoDrvier.cpp当中，完成了对CO_RXCAN[i]的填充（也即，接收RPDO数据）

memcpy((void*)&CO_RXCAN[i].Data, (void*)&Revc_Data_Temp_Buf[i_Temp][5], DLC);

2. 在User_Process2msIsr_Cli函数或者User_Process2msIsr函数当中，将CO_RPDO(i)当中的数据映射到ODE_Read_Signal_Input当中；

ODE_Read_Signal_Input[i].DWORD32[0] = CO_RPDO(i).DWORD32[0];

ODE_Read_Signal_Input[i].DWORD32[1] = CO_RPDO(i).DWORD32[1];

3. 在User_SigRefreshInput当中，将ODE_Read_Signal_Input结构体当中的数据映射到pISigShMemory（PLC的输入）当中；

memcpy((unsigned char *)pISigShMemory->area + Off, (unsigned char *)&(ODE_Read_Signal_Input[i]), Num) 。


**在CanopenMcp模块当中，Canopen与PLC IO是如何传递数据的：**

通过Can_SendMsg函数，将报文直接写入相应的Can寄存器，然后传输。

Can_SendMsg(CO_TXCAN + INDEX, INDEX)。

通过接收中断函数CO_CANrxTxErrIsr()，直接从can寄存器中读取相应的8字节数据，保存到canisr.Data当中。




