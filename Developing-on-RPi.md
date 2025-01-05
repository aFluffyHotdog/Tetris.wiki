Prerequisites:
- Have PiOS bullseye installed (cause OpenGL issues 👎 )

Setting up the Pi: (courtesy of https://github.com/raysan5/raylib/wiki/Working-on-Raspberry-Pi)
1. Clone from github using `git clone https://github.com/raysan5/raylib.git`
2. Build with this line `make PLATFORM=PLATFORM_DESKTOP GRAPHICS=GRAPHICS_API_OPENGL_21`
3. Here are some dependencies you might need:

```
sudo apt-get install --no-install-recommends raspberrypi-ui-mods lxterminal gvfs
sudo apt-get install libx11-dev libxcursor-dev libxinerama-dev libxrandr-dev libxi-dev libasound2-dev mesa-common-dev libgl1-mesa-dev
```
4. To make it can run a raylib program you can navigate to `raylib/examples`, then run the same build command.

After we've compiled raylib, let's worry about folder structure:
1. Create a `build` folder
2. Put `raylib.h` into an `include` folder
3. Put `raylib.a` into an `lib` folder
4. run `cmake -B build`
5. run `cmake --build build`
6. `cd build`
7. `./Tetris`

Logging into the Pi:
1. Connect the pi to the network with ethernet.
2. ssh into the pi with `ssh arcade@arcade.local` and the password `techteambestteam`

For testing the gpio pins, go to `~/arcade`. To build the program:
1. cd into `build`
2. use `make` to compile
3. execute the program with `sudo ./main`

Pi pinout
![image](https://github.com/user-attachments/assets/4186472f-51c1-49bc-b39a-368ebc176515)

[pigpio docs](https://abyz.me.uk/rpi/pigpio/cif.html)