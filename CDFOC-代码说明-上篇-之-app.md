代码基础框架和通讯框架和 bootloader 一样。这篇重点聚焦电机控制。

驱动芯片使用的是 drv8323rs，它通过 spi 做一些配置和状态查询，您完全可以改用 drv8323rh 或其它驱动芯片，就不需要占用一路 spi 接口。

drv8323 我们使用的是 3x pwm 模式，只需要 3 根 pwm 线，节省掉的另 3 根互补的 pwm 信号以及死区保护由 drv8323 内部自动生成。  
您也可以通过 stm32cubemx 修改 mcu 配置，使其输出 6 路 pwm 线，驱动一些不支持 3x pwm 模式的驱动芯片。

### 硬件重点

mcu timer 只使用了 tim1 做 pwm 输出，总共配置了 5 路 pwm，中间对齐模式，其中只有低 4 路真正输出到管脚，但只有低 3 路是用于 mos 控制，另一路管脚是方便抓波形调试（也可以配置为不输出）。

电流是低端采样，在 pwm 输出低电平的中心附近采样，编码器也是在同一时间读取，具体配置和实现：

pwm ch5 和 ch4 分别控制 adc 采样触发和编码器 spi 读取的触发，都是在 pwm 波形的下降沿触发，可以通过调整这两路 pwm 的 duty 值来调整触发的时间点。

pwm ch5 下降沿的时候，会输出 OC5REF 信号，这个信号在 tim1 的设置里面连接到 TRGO2 输出。  
而 adc1 和 adc2 设置为 联合采样，其中 injected 采样的触发条件设置为 `Timer 1 Trigger Out event2`, 也就是刚提到的 TRGO2 信号。  
这样以来，每当 ch5 下降沿的时候，adc1 和 adc2 就会按照各自 injected 模式配置好的通道和参数进行采样，采集到的即为电机的两路电流信号，另一路由采集到的两路计算得来。  
adc injected 采样完成会产生中断，中断服务函数是 app_motor.c 中的 HAL_ADCEx_InjectedConvCpltCallback，也是我们 foc 控制最核心的部分。  

pwm ch4 我们在 app_main 初始化函数里面同时开启了 ch4 的 中断和 dma，ch4 下降沿的时候，自动通过 dma 下拉编码器 spi 的 cs 脚，让编码器的数据锁存不变化。  
然后在同时到来的 ch4 溢出中断（非 dma 中断）里面使能编码器的 spi dma，此 dma 预先通过 encoder_isr_prepare 函数准备就续，dma 结束没有开中断。

HAL_ADCEx_InjectedConvCpltCallback 函数开头，会软件拉高 spi 的 cs 片选，然后读取 spi 读到的编码器数据，函数结尾的时候再读一次，如果两次不一致，表示首次读编码器的时候，spi dma 还没结束，数据不是最新的，需要调整 ch4 和 ch5 的 duty 设置，确保首次读到的编码器数据是最新的。此函数结尾，会调用 encoder_isr_prepare 为下一次读编码器做好准备。

如果当前为电机使能状态，HAL_ADCEx_InjectedConvCpltCallback 会通过 HAL_ADCEx_InjectedGetValue 读取采集到的 adc1 和 adc2 的数据。  
然后通过当前 adc_sel 设置，分配读到的 adc 值到相应的 ia ib ic 中的两者，3 者相加为 0 可以推算剩下一路的值。  

既然单次只需要采集 2 路电流，另一路电流可以算出来，为何还要搞 3 路电流采样？  
因为当某一路 pwm 输出接近甚至达到 100% 的时候，采集该路电流会有很大的干扰（因为 pwm 刚切换，隔的时间太短，电流还没稳定下来，pwm 切换的噪音也会干扰到 adc 采样）。  
所以我们后续会判断，当前采样的两路 pwm 中如果有一路输出太大，就会切换到 pwm 输出较小的两路来采样电流。  
如果不需要 pwm 输出开到很大，譬如最大只开到 90%，那么可以改为只使用 2 路采样。

为了不干扰 Injected 采样时机，Regular 的 adc 采样也在 HAL_ADCEx_InjectedConvCpltCallback 中启动，免得 Regular 采样进行的时候被 Injected 打断（虽然硬件支持打断，但还是担心有不良影响）。