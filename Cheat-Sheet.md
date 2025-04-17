# ZFB Helper Functions
```C
void ZFB_Exit(ZFB_Device *dev); // Clean up the framebuffer junk, unallocate it. Does not Exit the program
void ZFB_Print(const char* text); // For printing in raw mode, essentially just does an /r /n
void ZFB_DInfo(void); // Just a set of debugging info

// Linux
void ZFB_RawMode(void); // In case of being inside an TTY, you can set the terminal to Raw Mode
void ZFB_ExitRawMode(void); // To exit it
```

# Renderer

```C
typedef struct
{
  char *path;
  int fb;
  uint8_t *fbp;
  size_t screensize;
} ZFB_Device;
typedef struct
{
  uint8_t r,g,b;
} ZFB_Color;
typedef struct
{
  char *path;
  int w, h;
} ZFB_Texture;
typedef struct
{
  int x, y,
  w, h;
  ZFB_Texture* texture;
} ZFB_Rect;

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
void ZFB_EventInit(void); // Initializes the Eventsystem
int ZFB_PushEvent(const ZFB_Event* event); // Pushes a new event in the Eventsystem
int ZFB_PollEvent(ZFB_Event* event); // Puts event into a Queue
void ZFB_EventShutdown(void); // Shut down the Eventsystem
```

# Key Input
```C
void ZFB_InitInput(void); // Detects and opens the keyboard device
void ZFB_CloseInput(void); // Closes the device
void ZFB_ProcessKeyboard(void); // Reads events and pushes ZFB_Events
int ZFB_IsKeyPressed(int key); // Returns whatever key is currently held down
```