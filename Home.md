# Linux Fast Boot on Dra7xx-evm
How to define the booting time?
The booting time we defined here is from the board be powered up to the main application working and main application be showed directly to the end user, for example: for the media play purpose board, the booting time count to the first video frame be shown on the screen.
* * * * * * * 
##For minimizing the booting time, some methods be tried:
1. `Optimizing for performance`
1. `Remove unnecessary modules at boot time`
1. `Start main application at the first time after the kernel be boot up`

***

### Optimizing for performance:
U-Boot:
1. **Enable MMU and L2-Cache.**