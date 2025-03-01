> Now, we will try to communicate with this device using UART
> I am using a UART to TTL converter 


![image](https://github.com/user-attachments/assets/c73191d7-ad6a-45ab-a8eb-88e0c1e0a651)

> I am using stm32 L432 Board 
![image](https://github.com/user-attachments/assets/609bee76-0f2a-41fb-8fca-0fc451c95e1c)

I am referring to the datasheet of the MCU 
> STM32L432KC
[Datasheet of MC](https://www.st.com/resource/en/datasheet/stm32l432kc.pdf)
[Reference Manual of MC](https://www.st.com/resource/en/reference_manual/rm0351-stm32l47xxx-stm32l48xxx-stm32l49xxx-and-stm32l4axxx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)

***

I will be using STM32 Cube IDE in this context but I am not using HAL so I created  an EMPTY project 
![image](https://github.com/user-attachments/assets/46a88aaa-3bbc-4af1-8956-63e1bf6574e6)

Firstly, I want to look at the Block diagram of this chip to understand what UART is present in this chip 
![image](https://github.com/user-attachments/assets/3427b30e-00af-4ade-9155-04fd375a6bc1)

> USART2 is connected to the AHB/APB1 bus 
I decided to use USART2
![image](https://github.com/user-attachments/assets/a99c7490-a7b3-454b-813a-794439d94b90)
I want to recap about the UART first 
UART, or universal asynchronous receiver-transmitter, is one of the most used device-to-device communication protocols. 
![image](https://github.com/user-attachments/assets/781ab6f9-1fff-4a1b-aa5d-9e5df9ca76d0)
[Serial Port Complete](https://www.8051projects.net/files/public/1347193247_22104_FT57363_serial-port-complete-com-ports-usb-virtual-com-ports-and-ports-for-embedded-systems-complete-guides-series.9781931448062.31506.pdf)

> A serial port is a computer interface that transmits data one bit at a time. In common usage, "serial port” refers to interfaces that utilize a specific asynchronous protocol. These include RS-232 ports on PCs and numerous serial ports in embedded systems. Most serial ports are bidirectional, meaning they can send and receive data. Although transmitting one bit at a time may seem inefficient, it offers advantages, such as using low-cost cables and compact connectors.
![image](https://github.com/user-attachments/assets/eb309459-fcad-4953-9611-963f1f7ab30d)

## > Comparison of Serial Communication 
![image](https://github.com/user-attachments/assets/d241fcfb-923c-4afd-ad3f-1a61c017bec9)
![image](https://github.com/user-attachments/assets/089755d5-0301-412a-8a58-82709e139832)


