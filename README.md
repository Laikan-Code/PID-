# STM32F103 多档位温控电机调速系统
基于 STM32F103C8T6 设计，采集 AHT20 环境温度，分段 PID 控制电机转速；集成 W25Q64 故障日志存储、RTC 低功耗定时唤醒、串口自定义指令交互，两层自制 PCB 整机方案。
# 1、项目功能清单
## 1.1 温度采集
硬件 I2C 读取**AHT20**温湿度
## 1.2 分段PID调速
high/medium/low三档独立**PID**参数，温度分段调速
## 1.3 存储模块
SPI驱动**W25Q64**，记录高温故障历史记录
## 1.4 故障预处理
短时间内多次高温报警，系统进入待机状态，10s后重新恢复,可以通过更改`RTC_SetAlarm(now + 10);`项进行更改，如此处10换成100就是100S后重新恢复
## 1.5 串口交互
**USART**指令读取历史故障、手动修改**PID**挡位
# 2、硬件相关板块
## 2.1 BOM
|Quantity|Comment|Footprint|
|-|-|-|
|3|100nf|C0805|
|2|680uF|CAP-TH_BD8.0-P3.50-D0.6-FD-H12.0|
|1|0.96OLED模块_4P|0.96OLED_4P|
|2|1K|R0805|
|1|SS-12D06G5|SW-TH_SS-12D06G5|
|2|SH-6X6X4.3H-CJ|SW-TH_SH-6X6X4.3H-CJ|
|1|MP1584EN模块|NULL|
|1|W25Q64|NULL|
|1|TB6612|NULL|
|1|AHT20|NULL|
|1|BX-PH2.0-6PWZ|CONN-TH_6P-P2.00_BX-PH2.0-6PWZ|
|1|stm32f103c8t6|NULL|
|1|BSMD1812-300-24V|F1812|
|1|HDR-F_2.54_1x4P|HDR-TH_4P-P2.54-V-F|
|1|KH-TYPE-C-2P|USB-SMD_KH-TYPE-C-2P|
|1|排母1*6P|NULL|
|4|排母1*2P|NULL|
|2|排母1*8P|NULL|
|2|排母1*4P|NULL|
|2|排母1*20P|NULL|
## 2.2 PCB原理图
[原理图]<img width="1487" height="1046" alt="image" src="https://github.com/user-attachments/assets/1473b7a2-38c2-4b71-8552-c6b8d654f2bd" />
## 2.3 PCB布线
[PCB布线]<img width="766" height="676" alt="image" src="https://github.com/user-attachments/assets/33b4c2d6-7963-461d-ba97-b87aaffc0cca" />
## 2.4 PCB材质
- 两层板 1oz 铜箔
- FR4
# 3、软件架构说明
## 3.1 驱动框架
[驱动框架]<img width="1701" height="975" alt="image" src="https://github.com/user-attachments/assets/0d16af3a-92bb-4560-87d6-b7b30b8c0e92" />
# 3.2 底层驱动
1. AHT20-硬件I2C-温度数据采集
2. W25Q64-硬件SPI-警告数据记录
3. USART-串口通信-上位机数据传输
4. RTC-实时时钟-记录故障发生时间
5. PID-增量式PID-`float delta_out = Kp * (err - err_last)//自增式PID
				+ Ki*err
				+ Kd * (err - 2 * err_last + err_prev);`
## 3.3业务逻辑层
- 利用AHT20获取实时温度
- 设定不同温度区间对应的目标转速
- TIM定时中断获取编码器转速及转速误差
- PID通过误差算出PWM占空比
- 设置警告温度`if(temp>40)
{
	telecom_cnt++;
	if(telecom_cnt==100)
	{
		Run_Event=Overheat;//标识此时故障类型为温度过高
		W25Q64_onlywdata(telecom_ipcnt,  Run_Event);//把故障记录在W25Q64指定地址
		Rtc_time[telecom_forcnt]=RTC_GetCounter();//记录故障发生时间
		telecom_forcnt++;//记录次数+1
		telecom_ipcnt+=6;//记录地址+1
		telecom_cnt=0;//高温状态持续时间清0
	}
}`
- 当温度持续超过阈值
- 设置ALM闹钟
- 设备待机
# 4、串口指令
- one 设置电机挡位为Low
- two 设置电机挡位为Medium
- three 设置电机挡位为High
- err 向USART发送发送故障类型
- erase 擦除W25Q64指定地址数据
# 5、开源协议
- MIT
# 6、后续优化计划
- 移植HAL库
- 移植 FreeRTOS
- 优化低功耗
- 优化业务逻辑
# 7、烧录方式
- ST-LINK 下载器烧录固件
