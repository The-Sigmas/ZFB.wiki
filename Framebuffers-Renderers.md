# Linux
## Framebuffer device
Development with the Framebuffer device is pretty straight forward since it's the main thing ZFBs render was designed for.
## DRM
Development with the DRM is not supported yet, though development will start on the dev builds soon.

# *NIX/Like
Support for *NIX/Like systems isn't being developed yet, though if you have `mmap` support with a direct Framebuffer device access, development might be possible.

# Windows
**NOTE:** *Windows support is still experimental, in case of any bugs please leave an issue!*
## WinGDI
Make sure to use the `ZFB_Present` function each render loop to "present" the framebuffer to the GDI window
