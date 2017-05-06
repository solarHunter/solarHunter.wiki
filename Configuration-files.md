The engine loads at runtime some configuration files to avoid global variables and hardcode shit.

This configuration is stored in a CConfiguration instance in `Crunch.Configuration.Options`

This object is a `std::map<std::string, std::string>`, additional work (atoi, atof...) may be needed in order to parse the values to int, float or whatever.
An example can be found [here](https://github.com/solarHunter/solarHunter/blob/master/src/states/pause.cpp#L23)

## structure

.conf files loaded into SolarHunter must follow the following guidelines

- KEY=VALUE, no spaces
- One entry per line
- No extra blank lines
- No headers nor comments

Right now only one file is loaded, this is solarhunter.conf. Graphic configurations can be found in this file.

## internal variables

#### fullscreen

Boolean (0 - 1)

enables/disables fullscreen, default 0

#### resolution_x

Integer

X-axis resolution, default 800px

#### resolution_y

Integer

Y-axis resolution, default 600px

#### hw_accelerated

Boolean (0 - 1)

Enable/disable Hardware acceleration, not sure if it'll work without it tho, default 1


#### vsync

Boolean (0 - 1)

Enable/disable Vertical syncronization, default 1