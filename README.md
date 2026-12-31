# Self-Balancing-Tetrahedral
self balancing tetrahedral using flywheels and etc

## Public Onshape Link
https://cad.onshape.com/documents/7ca6428c36ed71f82f23007d/w/17a74ca4459233123a35c032/e/0aca0b7236f27bdafdba3da6

current step file is an export in "bouncing + mounts"

## AI disclosure
 used claude to expand my MuJoCo setup for  simulations expanded from a simple MuJoCo boilerplate(which will not be used or present in the real robot). 

 used claude to assist in writing training code for standup and balance controller (will only use numbers that was produced by controller and code will not be used in the real robot)
 
 Helped with finding links of motors, datasheets and parts

 journal entries that include AI coding:
 "picking new motors" around 3 hours was AI coding
 "simulated for motor selection" around 4.5 hours of that was AI coding


## Credits
- [SimpleFOC](https://github.com/simplefoc/Arduino-FOC) (MIT) - motor control
- [ESP32-TWAI-CAN](https://github.com/handmade0octopus/ESP32-TWAI-CAN) (MIT) - CAN
- [Fusion](https://github.com/xioTechnologies/Fusion) (MIT) - tilt sensing
- [genann](https://github.com/codeplea/genann) (zlib) - runs the neural network
- Simulated in [MuJoCo](https://github.com/google-deepmind/mujoco)
