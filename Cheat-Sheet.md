# ZFB Engine Cheatsheet

## renderer.h

### Structs

```c
typedef struct {
    uint32_t *fb;
    unsigned int width, height;
    const char *title;
    HWND hwnd;
    BITMAPINFO bmi;
} ZFB_Device; // Windows

typedef struct {
    char *path;
    int fb;
    uint8_t *fbp;
    unsigned int width, height;
    size_t screensize;
} ZFB_Device; // Linux

typedef struct {
    uint8_t r, g, b;
} ZFB_Color;

typedef struct {
    char *path;
    int width, height;
} ZFB_Texture;

typedef struct {
    ZFB_Vector2 position;
    int width, height;
    float rotation;
    ZFB_Texture* texture;
} ZFB_Rect;
````

### Color Constants

```c
#define ZFB_Red      ((ZFB_Color){255, 0, 0})
#define ZFB_Green    ((ZFB_Color){0, 255, 0})
#define ZFB_Blue     ((ZFB_Color){0, 0, 255})
#define ZFB_White    ((ZFB_Color){255, 255, 255})
#define ZFB_Black    ((ZFB_Color){0, 0, 0})
#define ZFB_Yellow   ((ZFB_Color){255, 255, 0})
#define ZFB_Cyan     ((ZFB_Color){0, 255, 255})
#define ZFB_Magenta  ((ZFB_Color){255, 0, 255})
#define ZFB_Gray     ((ZFB_Color){128, 128, 128})
#define ZFB_Orange   ((ZFB_Color){255, 165, 0})
#define ZFB_Purple   ((ZFB_Color){128, 0, 128})
#define ZFB_Brown    ((ZFB_Color){165, 42, 42})
```

### Utility Functions

```c
uint32_t rgbToHex(uint8_t r, uint8_t g, uint8_t b);
uint32_t rgbToBgr(uint32_t color);
```

### Framebuffer/Window Management

```c
void ZFB_InitFB(ZFB_Device *dev);
void ZFB_UpdateFB(ZFB_Device *dev);
```

### Drawing

```c
void ZFB_DrawRect(ZFB_Device dev, ZFB_Rect rect, ZFB_Color* color);
void ZFB_DrawUnrotatedRect(ZFB_Device dev, ZFB_Rect rect, ZFB_Color* color);
void ZFB_DrawRotatedRect(ZFB_Device dev, ZFB_Rect rect, ZFB_Color* color);
void ZFB_DrawBG(ZFB_Device dev, ZFB_Color* color, ZFB_Texture* tex);
```

### Texture Management

```c
ZFB_Texture* ZFB_LoadTexture(const char* texturePath);
void ZFB_FreeTextures();
```

### Windows-only Functions

```c
void ZFB_Present(ZFB_Device dev);
void ZFB_CreateWindow(ZFB_Device *dev, HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nShowCmd);
```

---

## zfb.h

### Core Functions

```c
void ZFB_SyncEntity(ZFB_Rect* rect, ZFB_Entity entity);
void ZFB_Print(const char* text);
```

### Linux-only

```c
void ZFB_Exit(ZFB_Device *dev);
void ZFB_DInfo();
```

---

## key\_input.h

### Constants

```c
#define INPUT_PATH "/dev/input/"
#define DEBUG 1
```

### Input Functions

```c
void ZFB_InitInput();              // Setup input device
void ZFB_CloseInput();             // Cleanup
void ZFB_ProcessKeyboard();        // Poll key events
int  ZFB_IsKeyPressed(int key);    // Check if key is held
void ZFB_RawMode();                // Enable raw input
void ZFB_ExitRawMode();            // Disable raw input
```

---

## event.h

### Event Types

```c
typedef enum {
    ZFB_EVENT_NONE = 0,
    ZFB_EVENT_KEYDOWN,
    ZFB_EVENT_KEYUP,
    ZFB_EVENT_QUIT,
} ZFB_EventType;
```

### Event Structure

```c
typedef struct {
    ZFB_EventType type;
    union {
        struct { int key_code; } key;
    } data;
} ZFB_Event;
```

### Event Handling Functions

```c
void ZFB_EventInit(void);
int ZFB_PushEvent(const ZFB_Event* event);
int ZFB_PollEvent(ZFB_Event* event);
void ZFB_EventShutdown(void);
```

---

## engine.h

### Constants

```c
#define ZFB_ROT_EPS 0.001f
```

### Structs

```c
typedef struct {
    float x;
    float y;
} ZFB_Vector2;

typedef struct {
    ZFB_Vector2 position;
    ZFB_Vector2 velocity;
    ZFB_Vector2 acceleration;
    float mass;
    bool gravity;
    float rotation;
    float angularVelocity;
    float angularAcceleration;
} ZFB_PhysicsBody;

typedef struct {
    int id;
    ZFB_PhysicsBody physics;
    int width, height;
} ZFB_Entity;

typedef struct {
    float DAMPING;
    float GRAVITY;
    float MAX_VELOCITY;
} ZFB_WorldPhysicsProperties;
```

### Physics Functions

```c
void ZFB_ApplyForce(ZFB_Entity *entity, ZFB_Vector2 force);
void ZFB_ApplyForceLocal(ZFB_Entity *entity, ZFB_Vector2 lf);
void ZFB_ApplyTorque(ZFB_Entity *entity, float torque);
void ZFB_UpdatePhysics(ZFB_Entity *entity, float dt);
void ZFB_NewWPP(ZFB_WorldPhysicsProperties nwpp);
```

### Collision Detection

```c
int ZFB_CheckCollision(ZFB_Entity a, ZFB_Entity b);
int ZFB_ObbOverlap(const ZFB_Entity *a, const ZFB_Entity *b);
int ZFB_Collide(const ZFB_Entity *a, const ZFB_Entity *b);
void ZFB_EntityCorners(const ZFB_Entity *e, ZFB_Vector2 out[4]);
```