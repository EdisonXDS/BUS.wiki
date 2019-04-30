Dance floor is made of 9 panels and each panel has 9 RGB LED. In addition, each led is controlled by 3 bits so the total is 243 bits.

**Topography：** The topography looks like a 'S'. The data will sent by FPGA and each block has a shift register and logic gate. So one process is sent from the first one to the last one.

**Protocol:** The protocol I use is SPI. SPI needs four lines which includes SCK, MOSI, MISO and nss. It is very fast which supply over 10 Mps transmission. Therefore, the time we need is only 243/10=24.3 us. 

**Total cost:** 

FPGA-$45

Calbe-$10

Shift Register-$0.49/pics - total is $4.5

Total is $59.5
