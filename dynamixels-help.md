## Dynamixel Shield for Arduino from Robotis
### Dynamixel shield Documentation
http://emanual.robotis.com/docs/en/parts/interface/dynamixel_shield/

You need to quickly see the documentation in order to 
* correctly switch the switch button to upload your arduino code versus running the motors.
* how to power the dynamixel motors. 
1. Whether you use the Arduino’s SMPS connector or the Dynamixel shield’s power input connector, you need to correctly leave or remove the jumper cap. (remarks: when using the dynamixel's power input, it actually doesn't matter...)
2. switch the power button on the shield. 

### Forum
http://en.robotis.com/service/forum.php?

relevant questions until now:
http://en.robotis.com/service/forum.php?page=1&sfl=wr_subject%7C%7Cwr_content&save_sca=&stx=dynamixel+shield

### Github
https://github.com/ROBOTIS-GIT/Dynamixel2Arduino/tree/master

### Test
Tested with Arduino 1.8.9 and with the dynamixel2Arduino library directly downloaded from the arduino library manager and the master version of github from Robotis. After changing the version to 1 and the baudrate, so it matches my own motor baudrate that I was using, the example position_mode worked. But not the example velocity_mode.
I posted on the forum:
http://en.robotis.com/service/forum_view.php?slg=&page_type=&bbs_no=2407473