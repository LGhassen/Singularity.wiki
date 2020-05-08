Welcome to the Singularity wiki!

# What is singularity

Singularity is a KSP mod aimed at adding black hole shaders, including gravitational lensing and accretion disk.

Other possible uses include wormholes, stars with gravitational lensing, “white holes” ( a sort of black hole with negative gravity, pushing away light).

# How it works
Starting at the camera, light’s trajectory is traced around the black hole in a finite number of iterations. At every step the light’s trajectory is bent by the amount of gravity it should receive until it hits the black hole or we run out of iterations (usually the ray escapes at that point).

Once the exiting ray is determined, we try to find the resulting object color from the on-screen color+depth buffer, if that fails we try to retrieve it from a cubemap centered around the black hole. If no object is found we retrieve the color of the static galaxy background. This means you can see objects in the lensing effect whether they are on-screen or off-screen.

# Physical accuracy
This is not a physically correct simulation. The idea is relatively sound, and the force exerted by gravity fades by the square of the distance, but no real physical equations or constants are used.
The shader is based on Pim Schreurs’ Interstellar simulation.

# Configuration
## General settings
The resolutions of different cubemaps can be adjusted separately as follows:

`Singularity`
`{`
    `Singularity_config`
    `{`
        `galaxyCubemapResolution = 2048`
        `objectCubemapResolution = 2048`
    `}`
`}`

GalaxyCubemapResolution:
The resolution of the “skybox” showing the galaxy, it is the static background, this should be as high as your skybox resolution is, and is inexpensive to set to high values as it’s not re-rendered.
ObjectCubemapResolution :
The resolution of the dynamic objects around the blackhole, this is used when objects are off-screen but can be seen through the black hole, or when getting really close to the black hole. One face of this cubemap is rendered every frame, so if you have issues with performance turn this down, otherwise turn it up.

## Config files for black holes
The mod loads config files using the game’s configNode system.
The files should have the following structure:

``Singularity``
``{``
    ``Singularity_object``
    ``{``
        ``key=value``
    ``}``
``}``
###Config structure
Key values to use in your config file:


# Previewing configuration in-game
Start up your game and go in flight or in tracking station.
Once ingame bring up the mod UI using ALT+S (or modifier+S).

Once you have the UI up, it displays the list of loaded Singularity objects.
Select one and press “Edit Selected” and you can modify the config and test it ingame.
Note that Applying will not save your config to the config file, meaning it will be lost if you exit the game or change scenes. Copy it manually and paste it to your config file. You can also print the config to the log file. The config will also be logged when you apply it.
