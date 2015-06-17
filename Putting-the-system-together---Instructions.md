# The Car - Traxxas Rally 1/10

- Set everything up to run the car with the controller
- Open receiver box
- Disconnect the servo cables from the receiver box
- Remove antenna blue tube, there is a tiny screw at the bottom of it
- Stuffed the antenna in the receiver box 
- Close receiver box
- Place 4 stand off screws instead of regular screws to hold computer and sensors
- Attach extra battery for computer and sensors

# The Computing Board - Jetson TK1 from Nvidia
- Flash with the Grinch kernel 19.3.8 (https://devtalk.nvidia.com/default/topic/766303/embedded-systems/-customkernel-the-grinch-19-3-8-for-jetson-tk1-developed/) to enables more features
- Prevent updates from breaking your graphics:
    sudo apt-mark hold xserver-xorg-core
- Add Wi-Fi card