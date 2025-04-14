# ZFB Helper Functions
```C
void ZFB_Exit(ZFB_Device *dev); // Clean up the framebuffer junk, unallocate it. Does not Exit the program
void ZFB_Print(const char* text); // For printing in raw mode, essentially just does an /r /n
void ZFB_DInfo(); // Just a set of debugging info

// Linux
void ZFB_RawMode(); // In case of being inside an TTY, you can set the terminal to Raw Mode
void ZFB_ExitRawMode(); // To exit it
```

# Renderer

```C
void ZFB_InitFB(ZFB_Device *dev); // Initializes the Framebuffer with the set Parameters inside the ZFB_Device struct
void ZFB_DrawRect(ZFB_Devie dev, ZFB_Rect rect, ZFB_Color* color); // Draws an rectangle on given framebuffer device
void ZFB_DrawBG(ZFB_Device, ZFB_Color*, ZFB_Texture* tex); // A fancy function for drawing the background using a big rect, can autodetect screen sizes
ZFB_Texture* ZFB_LoadTexture(const char* texturePath); // Loads a texture into the memory, which can later also be unallocated using free(), make sure you don't forget to also free the texture path
```

# Engine
```C
void ZFB_ApplyForce(ZFB_Entity *entity, ZFB_Vector2 force); // Applies a force to an Entity
void ZFB_UpdatePhysics(ZFB_Entity *entity, float dt); // Use this inside a loop to basically "Commit" the updated physics, essentially just updates the position.
int ZFB_CheckCollision(ZFB_Entity a, ZFB_Entity b); // Pretty self explanatory, returns 1 on collision and 0 on non collision
```

# Events
```C

```