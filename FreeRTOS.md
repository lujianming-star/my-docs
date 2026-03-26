### 一、任务管理28

#### 1、选择时基

![img](https://i-blog.csdnimg.cn/blog_migrate/6d4ef651bb5d451ae10cad83a9a37886.png)

带OS操作系统时，操作系统选择Systick时基，HAL的时基要选择别的时钟

#### 2、参数配置

![img](https://i-blog.csdnimg.cn/blog_migrate/9a8506494573237ba81ba900c2d2cfee.png)

在middware中开启freertos。

##### (1)**Kernel settings：**

**USE_PREEMPTION**： Enabled：RTOS使用**抢占式调度**器；Disabled：RTOS使用协作式调度器（时间片）。
**TICK_RATE_HZ**： 值设置为1000，即周期就是1ms。RTOS系统节拍中断的频率，单位为HZ。
**MAX_PRIORITIES**： 可使用的最大优先级数量。设置好以后任务就可以使用从0到（MAX_PRIORITIES - 1）的优先级，其中0位最低优先级，（MAX_PRIORITIES - 1）为最高优先级。
**MINIMAL_STACK_SIZE**： 设置空闲任务的最小任务堆栈大小，以字为单位，而不是字节。如该值设置为128 Words，那么真正的堆栈大小就是 128*4 = 512 Byte。
**MAX_TASK_NAME_LEN**： 设置任务名最大长度。
**IDLE_SHOULD_YIELD**： Enabled 空闲任务放弃CPU使用权给其他同优先级的用户任务。
**USE_MUTEXES**： 为1时使用**互斥信号量**，相关的API函数会被编译。
**USE_RECURSIVE_MUTEXES**： 为1时使用递归互斥信号量，相关的API函数会被编译。
**USE_COUNTING_SEMAPHORES**： 为1时启用**计数型信号量**， 相关的API函数会被编译。
**QUEUE_REGISTRY_SIZE**： 设置可以注册的队列和信号量的最大数量，在使用内核调试器查看信号量和队列的时候需要设置此宏，而且要先将消息队列和信号量进行注册，只有注册了的队列和信号量才会在内核调试器中看到，如果不使用内核调试器的话次宏设置为0即可。
**USE_APPLICATION_TASK_TAG**： 为1时可以使用vTaskSetApplicationTaskTag函数。
**USE_TICKLESS_IDLE**： 置1：使能低功耗tickless模式；置0：保持系统节拍（tick）中断一直运行。假设开启低功耗的话可能会导致下载出现问题，因为程序在睡眠中，可用ISP下载办法解决。
**USE_TASK_NOTIFICATIONS**： 为1时使用**任务通知**功能，相关的API函数会被编译。开启了此功能，每个任务会多消耗8个字节。

##### (2)**Memory management settings：**

Memory Allocation： Dynamic/Static 支持动态/静态内存申请
TOTAL_HEAP_SIZE： 设置堆大小，如果使用了动态内存管理，FreeRTOS在创建 task, queue, mutex, software timer or semaphore的时候就会使用heap_x.c(x为1~5)中的内存申请函数来申请内存。这些内存就是从堆ucHeap[configTOTAL_HEAP_SIZE]中申请的。
Memory Management scheme： 内存管理策略 heap_4。

##### (3)**Hook function related definitions：**

**USE_IDLE_HOOK**： 置1：使用空闲钩子（Idle Hook类似于回调函数）；置0：忽略空闲钩子。
**USE_TICK_HOOK**： 置1：使用时间片钩子（Tick Hook）；置0：忽略时间片钩子。
**USE_MALLOC_FAILED_HOOK**： 使用内存申请失败钩子函数。
**CHECK_FOR_STACK_OVERFLOW**： 大于0时启用堆栈溢出检测功能，如果使用此功能用户必须提供一个栈溢出钩子函数，如果使用的话此值可以为1或者2，因为有两种栈溢出检测方法。

##### (4)**Software timer definitions：**

**USE_TIMERS**： 启用软件定时器。

##### (5)**Interrupt nesting behaviour configuration：**

**LIBRARY_LOWEST_INTERRUPT_PRIORITY**： 中断最低优先级。**LIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY**  ： 系统可管理的最高中断优先级。

#### 3、创建任务

![image-20241017171455229](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241017171455229.png)

**Task Name**： 任务名称
Priority： 优先级，在 FreeRTOS 中，数值越大优先级越高，0 代表最低优先级
**Stack Size** (Words)： 堆栈大小，单位为字，在32位处理器（STM32），一个字等于4字节，如果传入512那么任务大小为512*4字节
**Entry Function**： 入口函数
Code Generation Option： 代码生成选项
Parameter： 任务入口函数形参，不用的时候配置为0或NULL即可
**Allocation**： 分配方式：Dynamic 动态内存创建
Buffer Name： 缓冲区名称
Conrol Block Name： 控制块名称

#### 4、API说明

在freertos.c中自动创建了在cubemx中的任务

![image-20241017173504692](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241017173504692.png)

以及各个任务的主函数

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241017173543614.png" alt="image-20241017173543614" style="zoom:80%;" />

在main.c中会启动任务调度器

![image-20241017175054420](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241017175054420.png)

(1)**osThreadCreate()**	创建任务

(2)**osThreadTerminate()**	删除任务

(3)**osKernelStart()**	开启调度器

(4)**osDelay()**	相对延时.**用于阻塞延时，调用该函数后，任务将进入阻塞状态，进入阻塞态的任务将让出 CPU 资源。**

(5)**osDelayUntil()**	绝对延时

```c
void vTaskA( void * pvParameters ) 
{
    /* 用于保存上次时间。调用后系统自动更新 */ 
    static portTickType PreviousWakeTime; 
    /* 设置延时时间，将时间转为节拍数 */ 
    const portTickType TimeIncrement = pdMS_TO_TICKS(1000); 
    /* 获取当前系统时间 */ 
    PreviousWakeTime = osKernelSysTick();
    while (1)
    {
        /* 调用绝对延时函数,任务时间间隔为 1000 个 tick */ 
        osDelayUntil( &PreviousWakeTime，TimeIncrement ); 
        // 这里为任务主体代码 
 
    }
}
```

```c
//示例如下，在Task1的2000ms delay期间，Task2开始运行，printf输出1次LED1_TASK时，输出4次LED2_TASK
void LED1_Task(void const * argument)
{
  for(;;)
  {
	HAL_GPIO_TogglePin(LED_GPIO_Port,LED_Pin);
	printf("LED1_TASK\r\n");
    osDelay(2000);
  }
}
void LED2_Task(void const * argument)
{
  for(;;)
  {
	HAL_GPIO_TogglePin(LED_GPIO_Port,LED_Pin);
	printf("LED2_TASK\r\n");
    osDelay(500);
  }
}
```

```c
//按键key1，挂起任务1，按键key2，恢复任务1
void KEY_Task(void const * argument)
{
  for(;;)
  {
	  if(HAL_GPIO_ReadPin(KEY1_GPIO_Port,KEY1_Pin)==0)
	  {
		  vTaskSuspend(LED1Handle);
		  printf("led1_task 挂起\r\n");
	  }
	  if(HAL_GPIO_ReadPin(KEY2_GPIO_Port,KEY2_Pin)==0)
	  {
		  vTaskResume(LED1Handle);
		  printf("led1_task 恢复\r\n");
	  }	  
    osDelay(50);
  }
}
```

(6)**vTaskSuspend()**	挂起任务

```c
void vTaskSuspend( TaskHandle_t xTaskToSuspend )
参数	xTaskToSuspend： 挂起指定任务的任务句柄
```

**void vTaskSuspendAll( void )**	将所有任务挂起

(7)**vTaskResume()**	恢复被挂起的任务，在恢复的时候根据挂起时的状态继续运行

```c
void vTaskResume( TaskHandle_t xTaskToResume )
参数	xTaskToSuspend： 挂起指定任务的任务句柄
```

**xTaskResumeAll（）**	恢复所有任务

(8) **eTaskGetState()**	获取任务当前状态

```c
eTaskState eTaskGetState( TaskHandle_t xTask )
参数 	xTask： 任务句柄
//返回值
/* Thread state returned by osThreadGetState */
typedef enum
{
    eRunning = 0,
    eReady,           
    eBlocked,        
    eSuspended,      
    eDeleted,        
    eInvalid          
} eTaskState;

```

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241018164003540.png" alt="image-20241018164003540" style="zoom:80%;" />

需要先在Include parameters中使能eTaskGetState

### 二、消息队列29

#### 1、创建队列

![image-20241018205740514](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241018205740514.png)

- **Queue Name：** 队列名称

- **Queue Size：** 队列能够存储的最大单元数目，即队列深度

- **Item Size：** 队列中数据单元的长度，以字节为单位

- **Allocation：** 分配方式：`Dynamic` 动态内存创建

  在freertos.c中生成创建队列

  ![image-20241018204136496](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241018204136496.png)



(1)**创建一个新的队列**
使用动态内存的方式创建一个新的队列。

```c
osMessageQId osMessageCreate (const osMessageQDef_t *queue_def, osThreadId thread_id)
//参数	queue_def： 引用由osMessageQDef定义的队列
//thread_id： 线程ID或NULL
```

```c
QueueHandle_t xQueueCreate( UBaseType_t uxQueueLength, UBaseType_t uxItemSize )
//参数	uxQueueLength： 队列能够存储的最大单元数目，即队列深度

//uxItemSize： 队列中数据单元的长度，以字节为单位
//返回值	如果创建成功则返回一个队列句柄，用于访问创建的队列。如果创建不成功则返回 NULL，可能原因是创建队列需要的 RAM 无法分配成功
```

(2)**删除一个队列**
队列删除函数是根据消息队列ID直接删除的，删除之后这个消息队列的所有信息都会被系统回收清空，而且不能再次使用这个消息队列了。

```c
osStatus osMessageDelete (osMessageQId queue_id)
//参数	queue_id： 消息队列ID，表示的是要删除哪个想队列
```

```C
void vQueueDelete( QueueHandle_t xQueue )
//参数	xQueue： 消息队列句柄，表示的是要删除哪个想队列
```



#### 2、消息的发送与接收

(1)**向队列尾部发送一个队列消息**

```c
BaseType_t xQueueSend( QueueHandle_t xQueue, const void * pvItemToQueue, TickType_t xTicksToWait )
//参数	xQueue： 目标队列的句柄。这个句柄即是调用 xQueueCreate() 创建该队列时的返回值
//pvItemToQueue： 发送数据的指针。其指向将要复制到目标队列中的数据单元。
//xTicksToWait： 队列满时，等待队列空闲的最大超时时间.参数设置为 0，函数立刻返回。设置为 portMAX_DELAY 将导致任务无限阻塞.
//返回值	消息发送成功成功返回 pdTRUE，否则返回 errQUEUE_FULL
```

```c
BaseType_t xQueueSendFromISR( QueueHandle_t xQueue, const void *pvItemToQueue, BaseType_t *pxHigherPriorityTaskWoken )
//用于在中断服务程序中向队列尾部发送一个队列消息
```

```c
BaseType_t xQueueSendToFront( QueueHandle_t xQueue, const void * pvItemToQueue, TickType_t xTicksToWait )
//用于向队列队首发送一个消息
```

(2)**从一个队列中接收消息**

```c
BaseType_t xQueueReceive( QueueHandle_t xQueue, void *pvBuffer, TickType_t xTicksToWait )
//参数	xQueue： 被读队列的句柄。
//pvBuffer： 接收缓存指针。其指向一段内存区域，用于接收从队列中拷贝来的数据。
//xTicksToWait： 队列空时，阻塞超时的最大时间。
//返回值	队列项接收成功返回 pdTRUE，否则返回 pdFALSE
```

```C
BaseType_t xQueueReceiveFromISR( QueueHandle_t xQueue, void *pvBuffer, BaseType_t * const pxHigherPriorityTaskWoken )
//用于在中断服务程序中接收一个队列消息
```

```c
BaseType_t xQueuePeek( QueueHandle_t xQueue, void *pvBuffer, TickType_t xTicksToWait )
//从队列中接收数据单元，不同的是并不从队列中删出接收到的单元
```

(3)**用于查询队列中当前有效数据单元个数**

```c
UBaseType_t uxQueueMessagesWaiting( const QueueHandle_t xQueue )
//返回值	当前队列中保存的数据单元个数。返回 0 表明队列为空
```



#### 3、示例

```c
void Receive_Task(void const * argument)
{
    BaseType_t xReturn = pdTRUE;/* 定义一个创建信息返回值，默认为 pdTRUE */ 
    uint32_t r_queue; /* 定义一个接收消息的变量 */
  for(;;)
  { 
    while (1) 
    { 
        xReturn = xQueueReceive( myQueue01Handle,
                                  &r_queue, 
                                  portMAX_DELAY); 
        if (pdTRUE == xReturn) 
            printf("本次接收到的数据是%d\n\n",r_queue); 
        else 
            printf("数据接收出错,错误代码: 0x%lx\n",xReturn); 
    } 
    osDelay(100);
  }
}
```

```c
void Send_Task(void const * argument)
{
	BaseType_t xReturn;
	uint32_t data = 6;
  for(;;)
  {
	  if(HAL_GPIO_ReadPin(KEY1_GPIO_Port,KEY1_Pin)==0)
	  {
		  printf("send_data!\r\n");
		  xReturn = xQueueSend(myQueue01Handle,&data,0);
		  if(pdPASS != xReturn)
            printf("send fail!\r\n"); 
	  }
    osDelay(100);
  }
}
```



### 三、信号量30

**信号量（Semaphore）是一种实现任务间通信的机制，可以实现任务之间同步或临界资源的互斥访问**

#### 1、创建信号量

(1)二值信号量

在Timers and Semaphores添加

![image-20241019104600674](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241019104600674.png)

(2)计数信号量

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241019104748007.png" alt="image-20241019104748007" style="zoom:67%;" />

- **Semaphore Name：** 信号量名称
- **Count：** 计数信号量的最大值

#### 2、API说明

(1)**vSemaphoreDelete()**

**用于删除一个信号量，包括二值信号量，计数信号量，互斥量和递归互斥量。如果有任务阻塞在该信号量上，那么不要删除该信号量。**

| 函数 | void vSemaphoreDelete( SemaphoreHandle_t xSemaphore ) |
| ---- | ----------------------------------------------------- |
| 参数 | **xSemaphore：** 信号量句柄                           |

(2)**xSemaphoreGive()**

**用于释放信号量的宏。可以用于二值信号量、计数信号量、互斥量的释放。**

| 函数   | xSemaphoreGive( SemaphoreHandle_t xSemaphore ) |
| ------ | ---------------------------------------------- |
| 参数   | **xSemaphore：** 信号量句柄                    |
| 返回值 | 成功返回 pdTRUE，否则返回 pdFALSE              |

```c
xSemaphoreGiveFromISR( SemaphoreHandle_t xSemaphore)**
//从中断中释放一个信号量
```

(3) **xSemaphoreTake（）**

**用于获取信号量。**

```c
xSemaphoreTake( SemaphoreHandle_t xSemaphore, TickType_t xBlockTime )
//参数	xSemaphore： 信号量句柄
//xBlockTime： 等待信号量可用的最大超时时间，设置为 portMAX_DELAY ，则任务将一直阻塞在该信号量上.
//返回值	成功返回 pdTRUE，否则返回 errQUEUE_EMPTY
```

```c
xSemaphoreTakeFromISR()**
//从中断中获取一个信号量
```

#### 3、二值信号量示例

举例说明：可以控制：只有采集完数据后，才进行处理

```c
//sum是全局变量，通过设置信号量，只有当sum计算完成时，才进行读取，防止读取脏数据
//Send_Task优先级需要比receive要高
void Send_Task(void *argument)
{
	BaseType_t xReturn;
	volatile int i=0;
  for(;;)
  {
	  if(HAL_GPIO_ReadPin(KEY1_GPIO_Port,KEY1_Pin)==0)
	  {
		for(i=0; i<100000;i++)
		  sum++;
		xReturn = xSemaphoreGive(myBinarySem01Handle);
		if (xReturn == pdTRUE) 
			printf("myBinarySem01Handle 二值信号量释放成功!\r\n"); 
	  }
	  osDelay(20);
  }
}
```

```c
void Receive_Task(void *argument)
{
    BaseType_t xReturn;
  for(;;)
  {
	xReturn = xSemaphoreTake(myBinarySem01Handle,portMAX_DELAY);
	if (xReturn == pdTRUE) 
	{
		printf("myBinarySem01Handle 二值信号量获取成功!\r\n");
		printf("sum=%d\r\n",sum);
		sum=0;
	}
  }
}
```

#### 4、计数信号量示例

**二值信号量是长度为1的队列，而计数值信号量是长度大于0的队列**，**二值信号量常用于同步，计数值信号量常用于 事件计数、资源管理**

(1)**事件计数**(做包子和买包子)

**每次事件发生后，在事件处理函数中释放计数型信号量（计数型信号量的资源数加 1），其他等待事件发生的任务获取计数型信号量（计数型信号量的资源数减 1），这种场景下，计数型信号量的资源数一般在创建时设置为 0。**

(2)**资源管理**(停车位管理)

**在这种场合下，计数型信号量的资源数代表着共享资源的可用数量**

xSemaphoreCreateCounting( )
用于创建一个计数信号量，并返回一个句柄。

| 函数   | SemaphoreHandle_t xSemaphoreCreateCounting( UBaseType_t uxMaxCount, UBaseType_t uxInitialCount) |
| ------ | ------------------------------------------------------------ |
| 参数   | uxMaxCount： 计数信号量的最大值，当达到这个值的时候，信号量不能再被释放<br/>uxInitialCount： 创建计数信号量的初始值 |
| 返回值 | 如果创建成功则返回一个计数信号量句柄，用于访问创建的计数信号量。如果创建不成功则返回 NULL |

```c
//计数信号量为5，即5个停车位，按下key1获取一个，按下key2释放1个
void Take_Task(void *argument)
{
	BaseType_t xReturn;
  for(;;)
  {
	if (HAL_GPIO_ReadPin(KEY1_GPIO_Port,KEY1_Pin)==0) 
	{
		vTaskDelay(80);
		if(HAL_GPIO_ReadPin(KEY1_GPIO_Port,KEY1_Pin)==0)
		{		
		/* 获取一个计数信号量 */ 
		xReturn = xSemaphoreTake(myCountingSem01Handle, 0); 
		if ( pdTRUE == xReturn ) 
			printf( "KEY1 被按下，成功申请到停车位。" ); 
		else 
			printf( "KEY1 被按下，不好意思，现在停车场已满！" ); 
		printf("可用资源数:%d\r\n",uxQueueMessagesWaiting(myCountingSem01Handle));
		}
	}
	vTaskDelay(20); //每 20ms 扫描一次
  }
}
```

```c
void Give_Task(void *argument)
{
	BaseType_t xReturn;
  for(;;)
  {
       if (HAL_GPIO_ReadPin(KEY2_GPIO_Port,KEY2_Pin)==0) 
        {
			vTaskDelay(80);
			if(HAL_GPIO_ReadPin(KEY2_GPIO_Port,KEY2_Pin)==0)
			{           
            xReturn = xSemaphoreGive(myCountingSem01Handle);/* 释放一个计数信号量 */
            if ( pdTRUE == xReturn ) 
                printf( "KEY2 被按下，释放 1 个停车位。" ); 
            else 
                printf( "KEY2 被按下，但已无车位可以释放！" ); 
			printf("可用资源数:%d\r\n",uxQueueMessagesWaiting(myCountingSem01Handle));
			}
		}			
		vTaskDelay(20); //每 20ms 扫描一次				
  }
}
```



### 四、互斥量31

任意时刻互斥量的状态只有两种，**开锁或闭锁**。当互斥量被任务持有时，该互斥量处于闭锁状态，这个任务获得互斥量的所有权。当该任务释放这个互斥量时，该互斥量处于开锁状态，任务失去该互斥量的所有权。**对于一般的互斥量，一个任务只能获取一次。**

#### 1、创建互斥量

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241019152823267.png" alt="image-20241019152823267" style="zoom: 67%;" />

#### 2、API说明

(1) **xSemaphoreCreateMutex()**

**用于创建一个互斥量，并返回一个互斥量句柄。**

| 函数   | xSemaphoreCreateMutex() |
| ------ | ----------------------- |
| 参数   | 无                      |
| 返回值 | 互斥量句柄              |

(2) **xSemaphoreCreateRecursiveMutex()**

**用于创建一个递归互斥量**，**它可以被同一个任务获取很多次，获取多少次就需要释放多少次**

| 函数   | xSemaphoreCreateRecursiveMutex() |
| ------ | -------------------------------- |
| 参数   | 无                               |
| 返回值 | 递归互斥量句柄                   |

(3) **vSemaphoreDelete()**
用于删除一个信号量，包括二值信号量，计数信号量，互斥量和递归互斥量。如果有任务阻塞在该信号量上，那么不要删除该信号量。

```c
void vSemaphoreDelete( SemaphoreHandle_t xSemaphore )
参数	xSemaphore： 信号量句柄
返回值	无
```

**互斥量的获取和释放的API与普通的信号量一致**

(4) **xSemaphoreTakeRecursive()**

**用于获取递归互斥量**

| 函数   | xSemaphoreTakeRecursive( xMutex, xBlockTime )      |
| ------ | -------------------------------------------------- |
| 参数   | xMutex： 信号量句柄<br/>xBlockTime： 阻塞时间      |
| 返回值 | 返回值	成功返回 pdTRUE，否则返回 errQUEUE_EMPTY |

(5)**xSemaphoreGiveRecursive**()

**用于释放一个递归互斥量，成功获取几次递归互斥量，就要使用释放几次,只有已持有互斥量所有权的任务才能释放它**

| 函数   | xSemaphoreGiveRecursive( xMutex ) |
| ------ | --------------------------------- |
| 参数   | **xMutex ：** 信号量句柄          |
| 返回值 | 成功返回 pdTRUE，否则返回 pdFALSE |

**递归互斥量实现了由谁持有锁就由谁释放，防止有别的任务提前对互斥量解锁**

#### 3、示例

```c
void C_Task(void *argument)
{
	BaseType_t xReturn;
  for(;;)
  {
        printf("HighPriority_Task 获取信号量\r\n"); 
        //获取互斥量 MuxSem,没获取到则一直等待 
        xReturn = xSemaphoreTake(myMutex01Handle,/* 互斥量句柄 */ 
                                portMAX_DELAY); /* 等待时间 */ 
        if (pdTRUE == xReturn) 
        {
            printf("HighPriority_Task Runing\r\n"); //闭锁，处理数据
        }
        //LED1_TOGGLE;  
        printf("HighPriority_Task 释放信号量!\r\n"); 
        xReturn = xSemaphoreGive( myMutex01Handle );//给出互斥量,开锁  
        vTaskDelay(1000); 
  }
}
```



### 五、事件32

- **事件是一种实现任务间通信的机制，主要用于实现多任务间的同步，无数据传输。 与信号量不同的是，它可以实现一对多，多对多的同步。即一个任务可以等待多个事件的发生**

- **每一位代表一个事件，任务通过“逻辑与”或“逻辑或”与一个或多个事件建立关联，形成一个事件组**

- 事件信息标记，**它有三个属性，分别是逻辑与，逻辑或以及是否清除标记。**

  <img src="https://i-blog.csdnimg.cn/blog_migrate/0b48f564e1bf250aa254b8c73886cf92.png" alt="img" style="zoom:80%;" />

```c
//头文件
#include "event_groups.h"
```

#### 1、创建事件

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241020114248769.png" alt="image-20241020114248769" style="zoom:67%;" />

#### 2、API说明

(1)**xEventGroupCreate()**

**用于创建一个事件组，并返回对应的句柄。**

| 函数   | EventGroupHandle_t xEventGroupCreate( void ) |
| ------ | -------------------------------------------- |
| 参数   | 无                                           |
| 返回值 | 事件句柄                                     |

(2)**vEventGroupDelete( )**

**当系统不再使用事件对象时，可以通过删除事件对象控制块来释放系统资源。**

| 函数   | void vEventGroupDelete( EventGroupHandle_t xEventGroup ) |
| ------ | -------------------------------------------------------- |
| 参数   | 事件句柄                                                 |
| 返回值 | 无                                                       |

(3)**xEventGroupSetBits（）**
**设置我们自己定义的事件标志位为 1，并且看看有没有任务在等待这个事件，有的话就唤醒它**。

| 函数   | EventBits_t xEventGroupSetBits( EventGroupHandle_t xEventGroup, const EventBits_t uxBitsToSet ) |
| ------ | ------------------------------------------------------------ |
| 参数   | xEventGroup： 事件句柄 <br />uxBitsToSet： 指定事件中的事件标志位。如设置 uxBitsToSet 为 0x08 则只置位位 3，如果设置 uxBitsToSet 为 0x09 则位 3 和位 0 都需要被置位 返回值	返回调用 xEventGroupSetBits() 时事件组中的值 |
| 返回值 | 返回调用 xEventGroupSetBits() 时事件组中的值                 |

(4)**xEventGroupSetBitsFromISR（）**

**xEventGroupSetBitsFromISR()是 xEventGroupSetBits()的中断版本**

| 函数   | BaseType_t xEventGroupSetBitsFromISR(EventGroupHandle_t xEventGroup, const EventBits_t uxBitsToSet, BaseType_t *pxHigherPriorityTaskWoken) |
| ------ | ------------------------------------------------------------ |
| 参数   | xEventGroup： 事件句柄 <br />uxBitsToSet： 指定事件中的事件标志位。<br />pxHigherPriorityTaskWoken： pxHigherPriorityTaskWoken 在使用之前必须初始化成 pdFALSE。调用 xEventGroupSetBitsFromISR() 会给守护任务发送一个消息，如果守护任务的优先级高于当前被中断的任务的优先级的话（一般情况下都需要将守护任务的优先级设置为所有任务中最高优先级），pxHigherPriorityTaskWoken 会被置为 pdTRUE，然后在中断退出前执行一次上下文切换 |
| 返回值 | 消息成功发送给守护任务之后则返回 pdTRUE，否则返回 pdFAIL。如果定时器服务队列满了将返回 pdFAIL |

(5) **xEventGroupWaitBits()**

用于获取事件组中的一个或多个事件发生标志，当要读取的事件标志位没有被置位时任务将进入阻塞等待状态。

| 函数   | EventBits_t xEventGroupWaitBits(const EventGroupHandle_t xEventGroup, const EventBits_t uxBitsToWaitFor, const BaseType_t xClearOnExit, const BaseType_t xWaitForAllBits, TickType_t xTicksToWait ) |
| ------ | ------------------------------------------------------------ |
| 参数   | **xEventGroup**： 事件句柄<br/>**uxBitsToWaitFor**： 一个按位或的值，指定需要等待事件组中的哪些位置 1。如果需要等待 bit 0 and/or bit 2 那么 uxBitsToWaitFor 配置为 0x05(0101b)。如果需要等待 bits 0 and/or bit 1 and/or bit 2 那么 uxBitsToWaitFor 配置为 0x07(0111b)<br/>**xClearOnExit**： pdTRUE：当 xEventGroupWaitBits()等待到满足任务唤醒的事件时，系统将清除由形参 uxBitsToWaitFor 指定的事件标志位。pdFALSE：不会清除指定的事件标志位。<br/>**xWaitForAllBits**： pdTRUE ： 当 形 参 uxBitsToWaitFor 指 定 的 位 都 置 位 的 时 候 ，xEventGroupWaitBits()才满足任务唤醒的条件，这也是“逻辑与”等待事件。pdFALSE：当形参 uxBitsToWaitFor 指定的位有其中任意一个置位的时候，这也是常说的“逻辑或”等待事件。<br/>**xTicksToWait**： 最大超时时间，单位为系统节拍周期，常量 portTICK_PERIOD_MS 用于辅助把时间转换成 MS |
| 返回值 | 返回事件中的哪些事件标志位被置位，返回值很可能并不是用户指定的事件位，需要对返回值进行判断再处理 |

(6) **xEventGroupClearBits（）**
用于清除事件组指定的位，如果在获取事件的时候没有将对应的标志位清除，那么就需要用这个函数来进行显式清除。

| 函数   | EventBits_t xEventGroupClearBits( EventGroupHandle_t xEventGroup, const EventBits_t uxBitsToClear ) |
| ------ | ------------------------------------------------------------ |
| 参数   | **xEventGroup**： 事件句柄<br/>**uxBitsToClear**： 指定事件组中的哪个位需要清除。如设置 uxBitsToSet 为 0x08 则只清除位 3，如果设置 uxBitsToSet 为 0x09 则位 3 和位 0 都需要被清除 |
| 返回值 | 事件在还没有清除指定位之前的值                               |

**xEventGroupClearBitsFromISR( )**  在中断中清楚标志位

#### 3、示例

```
#define KEY1_EVENT (0x01 << 0)		//0x01
#define KEY2_EVENT (0x01 << 1)		//0x02
```

```c
void LED_Task(void *argument)
{
	EventBits_t r_event; /* 定义一个事件接收变量 */ 
  for(;;)
  {
		r_event = xEventGroupWaitBits(myEvent01Handle, /* 事件对象句柄 */ 
                              KEY1_EVENT|KEY2_EVENT,/* 接收任务感兴趣的事件 */ 
                              pdTRUE, /* 退出时清除事件位 */ 
                              pdTRUE, /* 满足感兴趣的所有事件 */ 
                              portMAX_DELAY);/* 指定超时事件,一直等 */
		printf("r_event:%x\r\n",r_event);
        if ((r_event & (KEY1_EVENT|KEY2_EVENT)) == (KEY1_EVENT|KEY2_EVENT)) 
        { 
            /* 如果接收完成并且正确 */ 
            printf( "KEY1 与 KEY2 都按下\n"); 
            HAL_GPIO_TogglePin(LED_GPIO_Port,LED_Pin); //LED1 反转 
        } 
        else 
            printf ( "事件错误！\n"); 
  }
}
```

```c
void KEY_Task(void *argument)
{
  for(;;)
  {
	if (HAL_GPIO_ReadPin(KEY1_GPIO_Port,KEY1_Pin)==0) 
	{ 
		/* 触发一个事件 1 */ 
		xEventGroupSetBits(myEvent01Handle,KEY1_EVENT); 
	} 
	//如果 KEY2 被按下 
	if (HAL_GPIO_ReadPin(KEY2_GPIO_Port,KEY2_Pin)==0) 
	{ 
		/* 触发一个事件 2 */ 
		xEventGroupSetBits(myEvent01Handle,KEY2_EVENT); 
	} 
	vTaskDelay(20); //每 20ms 扫描一次 
  }
}
```



### 六、软件定时器33

**软件定时器在被创建之后，当经过设定的时钟计数值后会触发用户定义的回调函数。两次触发回调函数的时间间隔 xTimerPeriodInTicks 叫定时器的定时周期**

- 软件定时器使用了系统的一个队列和一个任务资源，软件定时器任务的优先级默
  认为 `configTIMER_TASK_PRIORITY`，为了更好响应，该优先级应设置为所有任务中最高的优先级。

#### 1、创建软件定时器

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241020160403122.png" alt="image-20241020160403122" style="zoom: 50%;" />

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241020160342118.png" alt="image-20241020160342118" style="zoom:67%;" />

- **Timer Name：** 定时器名称
- **Callback：** 回调函数名称
- **Type：** 定时器类型，`osTimerPeriodic`周期定时器，`osTimerOnce`单次定时器

```c
//头文件
#include "timers.h"
```



#### 2、API说明

(1) **xTimerCreate()**

**创建一个软件定时器，并返回一个句柄。**

| 函数   | TimerHandle_t xTimerCreate( const char * const pcTimerName, TickType_t xTimerPeriodInTicks, UBaseType_t uxAutoReload, void * pvTimerID, TimerCallbackFunction_t pxCallbackFunction ) |
| ------ | ------------------------------------------------------------ |
| 参数   | **pcTimerName**： 软件定时器名字<br/>**xTimerPeriodInTicks**： 软件定时器的周期，单位为系统节拍周期（即 tick）。<br/>**uxAutoReload**： 设置为 pdTRUE，那么软件定时器的工作模式就是周期模式。如果 uxAutoReload 设置为 pdFALSE，那么软件定时器为单次模式<br/>**pvTimerID**： 软件定时器 ID，数字形式。在回调函数里面根据 ID 号来处理不同的软件定时器<br/>**pxCallbackFunction**： 软件定时器的回调函数，当定时时间到达的时候就会调用这个函数，该函数需要用户自己实现 |
| 返回值 | 事件在还没有清除指定位之前的值                               |

(2) **xTimerStart（）**
**启动软件定时器。**

| 函数   | BaseType_t xTimerStart( TimerHandle_t xTimer, TickType_t xTicksToWait ) |
| ------ | ------------------------------------------------------------ |
| 参数   | xTimer： 要操作的软件定时器句柄<br/>xTicksToWait： 用户指定的超时时间，单位为系统节拍周期(即 tick)，如果在 FreeRTOS 调度器开启之前调用 xTimerStart()，该形参将不起作用 |
| 返回值 | 如果启动命令无法成功地发送到定时器命令队列则返回 pdFAILE，成功发送则返回 pdPASS。 |

**xTimerStartFromISR（）**

**在中断中启动软件定时器。**

| 函数 | BaseType_t xTimerStartFromISR( TimerHandle_t xTimer, BaseType_t *pxHigherPriorityTaskWoken ) |
| ---- | ------------------------------------------------------------ |
|      |                                                              |

(3) **xTimerStop（）**

停止一个软件定时器，让其进入休眠态。

| 函数   | BaseType_t xTimerStop( TimerHandle_t xTimer, TickType_t xBlockTime ) |
| ------ | ------------------------------------------------------------ |
| 参数   | **xTimer**： 要操作的软件定时器句柄<br/>**xBlockTime**： 用户指定超时时间，单位为系统节拍周期(即 tick)。如果在 FreeRTOS 调度器开启之前调用 xTimerStart()，形参将不起作用 |
| 返回值 | 如果停止命令在超时时间之前无法成功地发送到定时器命令队列则返回 pdFAILE，成功发送则返回 pdPASS。 |

**xTimerStopFromISR（）**

**在中断中停止一个软件定时器，让其进入休眠态。**

| 函数 | BaseType_t xTimerStopFromISR( TimerHandle_t xTimer, BaseType_t *pxHigherPriorityTaskWoken ) |
| ---- | ------------------------------------------------------------ |
|      |                                                              |

(4)**xTimerDelete()**

用于删除一个已经被创建成功的软件定时器，删除之后就无法使用该定时器，并且定时器相应的资源也会被系统回收释放。

| 函数   | BaseType_t xTimerDelete( TimerHandle_t xTimer, TickType_t xTicksToWait ) |
| ------ | ------------------------------------------------------------ |
| 参数   | **xTimer**： 要操作的软件定时器句柄<br/>**xTicksToWait**： 用户指定的超时时间，单位为系统节拍周期(即 tick)，如果在 FreeRTOS 调度器开启之前调用 xTimerStart()，该形参将不起作用 |
| 返回值 | 返回值	如果删除命令在超时时间之前无法成功地发送到定时器命令队列则返回 pdFAILE，成功发送则返回 pdPASS |

(5) **xTaskGetTickCount（）**

获取滴答定时器的计数值

| 函数   | TickType_t xTaskGetTickCount( void ) |
| ------ | ------------------------------------ |
| 参数   | 无                                   |
| 返回值 | 滴答定时器的计数值                   |

(6) **xTimerChangePeriod()**

设定或改变软件定时器的定时周期

| 函数   | #define xTimerChangePeriod( xTimer, xNewPeriod, xTicksToWait ) |
| ------ | ------------------------------------------------------------ |
| 参数   | **xTimer** :软件定时器句柄<br />**xNewPeriod**: 定时周期<br />**xTicksToWait** :超时事件 |
| 返回值 | 无                                                           |

#### 3、示例

在cubemx创建的软件定时器没有设定周期值，需要在默认Task中使用函数设定

```c
void StartDefaultTask(void *argument)
{
	xTimerChangePeriod(myTimer01Handle,5000,0);
	xTimerChangePeriod(myTimer02Handle,3000,0);
  for(;;)
  {
    osDelay(1);
  }
}
```

```c
//回调函数1,单次模式
void Callback01(void *argument)
{
    TickType_t tick_num1;   
    TmrCb_Count1++; /* 每回调一次加一 */  
    tick_num1 = xTaskGetTickCount(); /* 获取滴答定时器的计数值 */ 
    printf("Callback01 函数执行 %d 次", TmrCb_Count1); 
    printf("滴答定时器数值=%d\r\n", tick_num1); 
}
```

```c
//回调函数2,周期模式
void Callback02(void *argument)
{
    TickType_t tick_num2;   
    TmrCb_Count2++; /* 每回调一次加一 */ 
    tick_num2 = xTaskGetTickCount(); /* 获取滴答定时器的计数值 */   
    printf("Callback02 函数执行 %d 次", TmrCb_Count2); 
    printf("滴答定时器数值=%d\r\n", tick_num2); 
}
```



### 七、任务通知34

任务通知可以 **替代二值信号量、计数信号量、事件组，也可以替代长度为 1 的队列**

- 只能有一个任务接收通知消息，因为必须指定接收通知的任务。
- 只有等待通知的任务可以被阻塞，发送通知的任务，在任何情况下都不会因为发送失败而进入阻塞态。

#### 1、API说明

##### (1)xTaskNotifyGive()

**用于在任务中向指定任务发送任务通知，并更新对方的任务通知值（加 1 操作）**

| 函数   | #define xTaskNotifyGive( xTaskToNotify )                     |
| ------ | ------------------------------------------------------------ |
| 参数   | xTaskToNotify： 接收通知的任务句柄，并让其自身的任务通知值加 1 |
| 返回值 | 总是返回 pdPASS                                              |

​	vTaskNotifyGiveFromISR()

**用于在中断中向指定任务发送任务通知，并更新对方的任务通知值**

| 函数   | void vTaskNotifyGiveFromISR( TaskHandle_t xTaskToNotify)     |
| ------ | ------------------------------------------------------------ |
| 参数   | xTaskToNotify： 接收通知的任务句柄，并让其自身的任务通知值加 1 |
| 返回值 | 无                                                           |

##### (2)xTaskNotify()

**向指定的任务发送一个任务通知，带有通知值并且用户可以指定通知值的发送方式。**

| 函数   | BaseType_t xTaskNotify( TaskHandle_t xTaskToNotify, uint32_t ulValue, eNotifyAction eAction ) |
| ------ | ------------------------------------------------------------ |
| 参数   | **xTaskToNotify**： 接收通知的任务句柄<br />**ulValue**： 用于更新接收任务通知的任务通知值，具体如何更新由形参 eAction<br />**eAction**： 任务通知值更新方式，具体见下面表格 |
| 返回值 | 参数 eAction 为 eSetValueWithoutOverwrite 时，如果被通知任务还没取走上一个通知，又接收到了一个通知，则这次通知值未能更新并返回 pdFALSE，而其他情况均返回 pdPASS |

| eAction 取值                                   | 含义                                                         |
| ---------------------------------------------- | ------------------------------------------------------------ |
| eNoAction                                      | 对象任务接收任务通知，但是任务自身的任务通知值不更新，即形参 ulValue 没有用。 |
| eSetBits<br />类似事件标志                     | 对象任务接收任务通知，同时任务自身的任务通知值与 ulValue 按位或。如果 ulValue 设置为 0x01，那么任务的通知值的位 0 将被置为 1。同样的如果 ulValue 设置为 0x04，那么任务的通知值的位 2 将被置为 1。 |
| eIncrement                                     | 对象任务接收任务通知，任务自身的任务通知值加 1，即形参ulValue 没有用。这个时候调用 xTaskNotify() 等同于调用 xTaskNotifyGive()。 |
| eSetValueWithOverwrite                         | 对象任务接收任务通知，且任务自身的任务通知值会无条件的被设置为 ulValue。 |
| eSetValueWithoutOverwrite	类似深度为1的队列 | 对象任务接收任务通知，且对象任务没有通知值，那么通知值就会被设置为 ulValue。对象任务接收任务通知，但是上一次接收到的通知值并没有取走，那么本次的通知值将不会更新，同时函数返回 pdFALSE。 |

**xTaskNotifyFromISR()**

```c
BaseType_t xTaskNotifyFromISR( TaskHandle_t xTaskToNotify, uint32_t ulValue, eNotifyAction eAction, BaseType_t *pxHigherPriorityTaskWoken )
```
##### (3) **xTaskNotifyAndQuery()**

**xTaskNotifyAndQuery() 与 xTaskNotify() 很像，都是来实现通知的发送，不同的是多了一个附加的参数 pulPreviousNotifyValue 用于回传接收任务的上一个通知值。**

| 函数 | BaseType_t xTaskNotifyAndQuery( TaskHandle_t xTaskToNotify, uint32_t ulValue, eNotifyAction eAction, uint32_t *pulPreviousNotifyValue ) |
| ---- | ------------------------------------------------------------ |
| 参数 | **xTaskToNotify**： 接收通知的任务句<br/>**ulValue**： 用于更新接收任务通知的任务通知值<br/>**eAction**： 任务通知值更新方式<br/>**pulPreviousNotifyValue**： 对象任务的上一个任务通知值，如果为 NULL，则不需要回传，这个时候就等价于函数 xTaskNotify() |

**xTaskNotifyAndQueryFromISR()**

**xTaskNotifyAndQueryFromISR()是 xTaskNotifyAndQuery ()的中断版本**

##### (4) ulTaskNotifyTake()

**用于获取一个任务通知，获取二值信号量、计数信号量类型的任务通知。类似xSemaphoreTake()**

| 函数   | uint32_t ulTaskNotifyTake( BaseType_t xClearCountOnExit, TickType_t xTicksToWait ) |
| ------ | ------------------------------------------------------------ |
| 参数   | **xClearCountOnExit**： 设置为 pdFALSE 时，函数退出前，将任务的通知值减 1，可以用来实现计数信号量；设置为 pdTRUE 时，函数退出前，将任务通知值清零，可以用来实现二值信号量<br/>xTicksToWait： 超时时间，单位为系统节拍周期。 |
| 返回值 | 返回任务的当前通知值，在其减 1 或者清 0 之前                 |

​	


### 八、内存管理35

### 九、中断管理36

### 十、CPU使用37



