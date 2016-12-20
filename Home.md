Welcome to the RTWG wiki!


# Parameter description

[General Bar](https://github.com/tarTG/RTWG/wiki/Parameters_General) 

[Activation Bar](https://github.com/tarTG/RTWG/wiki/Parameters_Activation)

[Parameter Bar](https://github.com/tarTG/RTWG/wiki/Parameters)

[3DControls Bar](https://github.com/tarTG/RTWG/wiki/3DControls)


# Texture and Window adjustments

## Texture adjustment
Currently the texture size is set at compile time. This will change soon (though a config file). 
At the moment you have to change the code in the [main.cpp] (https://github.com/tarTG/RTWG/blob/master/src/main.cpp#L32) and recompile the code.

## Window adjustment  
The window can be resized during runtime. The 2D view will fit the window.
The 3D view has at the moment a problem with the viewport change, so it will look a bit strange.