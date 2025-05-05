# Linux
## Framebuffer device
Development with the Framebuffer device is pretty straight forward since it's the main thing ZFBs render was designed for.
## DRM
Development with the DRM is not supported yet, though development will start on the dev builds soon.

# *NIX/Like
Support for *NIX/Like systems isn't being developed yet, though if you have `mmap` support with a direct Framebuffer device access, development might be possible.

# Windows
Windows support is still being worked at. Currently only supported in the dev build.
## WinGDI
Pretty straight forward, give your ZFB_Device "gdi" as a path and make sure your main function is `WinMain`
