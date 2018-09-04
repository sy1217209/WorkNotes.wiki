# 有关OD的参数配置

```c++
//CanOpen模块支持的最大子节点数
#define  MAX_SUB_NODE          30


//每个子节点支持的RPDO与TPDO数
#define  MAX_NODE_PDO_NUM      58
/*******************************************************************************
   Setup CANopen
*******************************************************************************/
//作为SYNC报文生产者,向下属节点发送同步报文
#define CO_NO_SYNC				1			//(0 or 1), is SYNC (producer and consumer) used or not.

//EMG Consumer//每个下属节点有一个EMG报文
#define CO_NO_CONS_EMERGENCY	MAX_SUB_NODE			//接收下属节点的EMG报文

//EMG producerzzadd 20160513//主节点有一个EMG报文
#define CO_NO_PROD_EMERGENCY	1			//发送节点的EMG报文

//接收下属节点的数据,RPO个数仍需扩大 //整个从站网络的RPDO个数
#define CO_NO_RPDO				MAX_SUB_NODE*MAX_NODE_PDO_NUM			//(0 to 512*), number of receive PDOs.

//向下属节点发送数据,TPDO个数仍需扩大 //整个从站网络TPDO个数
#define CO_NO_TPDO				MAX_SUB_NODE*MAX_NODE_PDO_NUM			//(0 to 512*), number of transmit PDOs.

//对下属节点进行配置,作为SDO Client, 个数需扩大//每个下属节点都需要一个SDO
#define CO_NO_SDO_CLIENT		MAX_SUB_NODE			//(0 to 128*), number of SDO client channels.

//监视下属节点的状态, 作为heate beat consumer,个数需扩大//每个下属节点需要一个心跳报文
#define CO_NO_CONS_HEARTBEAT	MAX_SUB_NODE			//(0 to 255*), number of consumer heartbeat entries.

//用户自定义接收报文,目前暂无
#define CO_NO_USR_CAN_RX		0			//(0 to ...), number of user CAN RX messages.

//用户自定义发送报文,用于发送NMT报文,个数需扩大
#define CO_NO_USR_CAN_TX		1			//(0 to ...), number of user CAN TX messages.

//对象字典单元对象的最大字节数, 大小需确定
#define CO_MAX_OD_ENTRY_SIZE	58			//(4 to 256), max size of variable in Object Dictionary in bytes.

//SDO通讯的时间超时界限, 单位100ms
#define CO_SDO_TIMEOUT_TIME		5000			//[in 100*ms] Timeout in SDO communication.

//节点错误记录
#define CO_NO_ERROR_FIELD		8			//(0 to 254*), size of Pre Defined Error Fields at index 0x1003.

//PDO参数保留在字典中
#define CO_PDO_PARAM_IN_OD					//if defined, PDO parameters will be in Object Dictionary.

//SDO修改字典时需要教验
#define CO_VERIFY_OD_WRITE					//if defined, SDO write to Object Dictionary will be verified.

//>>字典是否从小到大排序
#define CO_OD_IS_ORDERED					//enable this macro, if entries in CO_OD are ordered (from lowest to highest index, then subindex). For longer Object Dictionaries searching is much faster. If entries are not ordered, disable macro.

```
**以上便是canopen网络当中，各个参数的设置。**


**如何设计各种报文的索引**
```c++
/*******************************************************************************
   Main variables for storing CAN messages
*******************************************************************************/
//extern  CO_CanMessage CO_RXCAN[];										 //Receive

#define CO_RXCAN_NMT       0												//0 index for NMT message
#define CO_RXCAN_CONS_EMG  1												//1 start index for EMG Msg
#define CO_RXCAN_SYNC     (CO_RXCAN_CONS_EMG + CO_NO_CONS_EMERGENCY)		//8 index for SYNC message,其实0x1a cod=7就是此
#define CO_RXCAN_RPDO     (CO_RXCAN_SYNC + CO_NO_SYNC)						//9 start index for RPDO messages
#define CO_RXCAN_SDO_CLI  (CO_RXCAN_RPDO + CO_NO_RPDO)						//41 start index for SDO client message (response)
#define CO_RXCAN_CONS_HB  (CO_RXCAN_SDO_CLI + CO_NO_SDO_CLIENT)				//48 start index for Heartbeat Consumer messages
#define CO_RXCAN_USER     (CO_RXCAN_CONS_HB + CO_NO_CONS_HEARTBEAT)			//55 start index for user defined CANrx messages

//extern  CO_CanMessage CO_TXCAN[];										//Transmit

#define CO_TXCAN_SYNC      0												//0 index for SYNC message//
#define CO_TXCAN_PROD_EMG  1												//1 start index for EMG Msg,//>>zzadd20160513，子站发送急停，主站不处理
#define CO_TXCAN_TPDO     (CO_TXCAN_PROD_EMG + CO_NO_PROD_EMERGENCY)		//2 start index for TPDO messages
#define CO_TXCAN_SDO_CLI  (CO_TXCAN_TPDO + CO_NO_TPDO)						//34 start index for SDO client message (request)
#define CO_TXCAN_USER     (CO_TXCAN_SDO_CLI + CO_NO_SDO_CLIENT)				//41 start index for user defined CANtx messages==33+7=40//>>主发管理,从发心跳

//total number of received/transmited CAN messages
#define CO_RXCAN_NO_MSGS  (1 + CO_NO_CONS_EMERGENCY + CO_NO_SYNC + CO_NO_RPDO +  CO_NO_SDO_CLIENT + CO_NO_CONS_HEARTBEAT + CO_NO_USR_CAN_RX)
#define CO_TXCAN_NO_MSGS  (CO_NO_SYNC + CO_NO_PROD_EMERGENCY + CO_NO_TPDO + CO_NO_SDO_CLIENT + CO_NO_USR_CAN_TX)

```
设计以重定义的目的就是，能够方便地通过相应的标识符来引用相应的通讯对象报文。

**对PDO报文数据的提取**
```c++
/*******************************************************************************
   Macros and Variables from CO_stack.c useful for user program
*******************************************************************************/
//PDO Data 
#if CO_NO_RPDO > 0
#define CO_RPDO(i)				CO_RXCAN[CO_RXCAN_RPDO+i].Data            //(0 <= i < CO_NO_RPDO)
#define CO_RPDO_New(i)			CO_RXCAN[CO_RXCAN_RPDO+i].NewMsg
#endif

#if CO_NO_TPDO > 0
#define CO_TPDO(i)              CO_TXCAN[CO_TXCAN_TPDO+i].Data            //(0 <= i < CO_NO_TPDO)
#define CO_TPDO_IDENT(i)        CO_TXCAN[CO_TXCAN_TPDO+i].Ident           //(0 <= i < CO_NO_TPDO)
#endif

//Heartbeat consumer - operating state of monitored nodes (type unsigned char)
//extern  unsigned char		    CO_HBcons_AllMonitoredOperational;//if no monitored nodes, variable is still true
#if CO_NO_CONS_HEARTBEAT > 0
//#define CO_HBcons_NMTstate(i)	CO_RXCAN[CO_RXCAN_CONS_HB+i].Data.BYTE8[1] //(0 <= i < CO_NO_CONS_HEARTBEAT)原来 定义 是 1？？？？？？？？？？？？？
#define CO_HBcons_NMTstate(i)	CO_RXCAN[CO_RXCAN_CONS_HB+i].Data.BYTE8[0] //(0 <= i < CO_NO_CONS_HEARTBEAT)
#endif

//Emergency Consumer 
#if CO_NO_CONS_EMERGENCY > 0
#define CO_EMGcons_ErrorCode(i)		CO_RXCAN[CO_RXCAN_CONS_EMG+i].Data.WORD16[0] //(0 <= i < CO_NO_CONS_EMERGENCY)
#define CO_EMGcons_ErrRegister(i)	CO_RXCAN[CO_RXCAN_CONS_EMG+i].Data.BYTE8[2] //(0 <= i < CO_NO_CONS_EMERGENCY)
#define CO_EMGcons_ErrBit(i)		CO_RXCAN[CO_RXCAN_CONS_EMG+i].Data.BYTE8[3] //(0 <= i < CO_NO_CONS_EMERGENCY)
#define CO_EMGcons_ErrVal(i)	    CO_RXCAN[CO_RXCAN_CONS_EMG+i].Data.WORD16[2] //(0 <= i < CO_NO_CONS_EMERGENCY)
#endif

```


