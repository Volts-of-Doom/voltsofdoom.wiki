SilverSpark consumes a texture atlas (ITextureAtlas) which is created by an external implementation (in this case, Volts of Doom's atlas implementation and  TextureManager). The textture manager's job is to read textures from the file system and build a definitive atlas. 

VOD's game loop takes in an initial state from configuration (Adventure), and runs at a fixed rate (configurable, but typically c. 20 ticks per second). 
It passes renderable information to SilverSpark on each iteration. 
SilverSpark takes this information and uses the texture atlas to display it to the screen..

VOD passes a list of renderable items, their locations and their velocities to SilverSpark.
SilverSpark runs its own logic loop at a higher cadence (e.g 100 or more ticks per second). It uses this loop to interpolate the position of each entity (possibly using compute-shaders), and on every iteration will pass the interpolated position and entity to its render loop, which is rate-unlimited (i.e. limited only by GPU capacity).
