To develop on the RPi
1. Connect the pi to the network with ethernet.
2. ssh into the pi with `ssh arcade@arcade.local` and the password `techteambestteam`

For testing the gpio pins, go to `~/arcade`. To build the program:
1. cd into `build`
2. use `make` to compile
3. execute the program with `sudo ./main`

Pi pinout
![image](https://github.com/user-attachments/assets/4186472f-51c1-49bc-b39a-368ebc176515)

[pigpio docs](https://abyz.me.uk/rpi/pigpio/cif.html)