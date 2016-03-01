## How To Build

### Windows
First, install Visual Studio community edition (preferably the latest version), CMake, and Git. Grab the Myo SDK binaries from online, [here](https://developer.thalmic.com/downloads).

Then, clone the myosim repo and follow these commands:

```
cmd> mkdir build
cmd> cd build
cmd> cmake .. -DMyo_INCLUDE_DIR=..\..\myo-sdk-win-0.9.0\include -DMyo_LIBRARY=..\..\myo-sdk-win-0.9.0\lib
cmd> cmake --build .
```

Take a look at the examples directory to see how to use the Myo Simulator framework! Also, use the [Myo-Intelligesture](https://github.com/sashashin/Myo-Intelligesture.git) convenience library to conveniently work with these poses.