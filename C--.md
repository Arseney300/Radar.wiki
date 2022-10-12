## C++
Main task is create radar control software on c++.   


## Code file hierarchy
doc/ -- documentation   
src/ -- code sources   
src/main.cpp -- main loop thread   
src/reg.hpp -- registers of radar   
src/radar.hpp -- header of radar main class   
src/radar.cpp -- implementaition of radar main class   
src/decoder.hpp -- header of decoder class   
src/decoder.cpp -- implementaition of doceder class   
src/render.hpp -- header of render class   
src/render.cpp -- implementation of render class   
src/config.hpp -- header of config class   
src/config.cpp -- implementation of config class   

## Architecture description
Software works in two threads:   
First is thread, which connect to radar, run it, set up it through configs from config file, and run main loop, where get data from radar and send it to some shared place.   
Second is thread, which get data from "some shared place", decode it and draw on the screen.   

## Communication with radar
Communication protocol is described in main wiki page.   
C++ Radar control software is using boost asio for connecting to the radar.   

## Decode

## Render

