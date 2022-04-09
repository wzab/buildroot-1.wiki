The DE0-Nano-SoC is a Cyclone-V-based board manufactured by Terrasic. It is already phased out, but many of them are still in use.
In particular, I have some of them in my students' lab, and maintaining Buildroot for them became an important task...

At the moment I have created two branches:
* WZ_DE0 - Is just for normal use and integration with FPGA designs prepared in Quartus.
* WZ_DE0_SPI_I2C - Additionally routes the SPI (SPIM0) and I2C (I2C2) to the FPGA fabric (of course, it must be appropriately configured in QSYS as well).