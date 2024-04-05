我们的代码工程是由 STM32CubeMX 自动生成的 Makefile 工程，调试手段以 printf 打印为主。

关于调试：  
目前，除了使用 printf 打印调试，万一遇到小概率死机等问题，可以参考这个文章，使用 jtag 查看 backtrace： https://blog.d-l.io/stm32g0-hardfault-debug-cn  
为何说 printf 打印比单步调试更先进也请看上面的文章。printf 除了打印到专门的调试串口，也可以通过用户 RS485 接口打印到上位机调试窗口。  
对于 M4 核，应该是可以在 HardFault_Handler 调用 _Unwind_Backtrace 显示函数调用关系，方便排查一些小概率死机的问题。  
早在我使用 STM32 F1 和 F4 系列芯片的时候，有这样操作过，后来使用 G0 系列 M0+ 内核，由于内核精简过，不支持 backtrace，所以后来使用 G4 系列也默认没有在 HardFault_Handler 中添加 backtrace 调试。  
如果想尝试 backtrace 打印，可以参考 `cdnet/utils/cd_list.c` 结尾的代码，使用 gcc 自带的 _Unwind_Backtrace.

关于编译环境：  
Makefile 工程可以方便用户简化开发环境的搭建，因为 IDE 有很多家，我如果选择其中一家，只能方便一部分用户，而给其余的用户带来不便。  
而 Makefile 工程编译方便，且是跨平台的，只需要在 Arm 官方网站的 "GNU Arm Embedded Toolchain Downloads" 页面下载您系统相应版本的 `gcc-arm-none-eabi`， 然后安装 make 工具，最后敲一下 make 命令，固件就编译好了。  
而且学习 makefile 和 gcc 知识对上位机等其它程序开发，以及对后续学习嵌入式 linux 也有帮助。  
能使用 linux 为主系统环境则更加理想，10 年 linux 使用经验和 10 年 windows 使用经验哪个更有价值不用我多说。  
如果您还是想使用其它 IDE 开发环境，可以参考这篇文章：https://github.com/dukelec/cdstep/wiki/改用-Keil-MDK-编译工程

