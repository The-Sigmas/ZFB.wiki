```C
void ZFB_ToggleFullscreen();

/* time Management */
float ZFB_Time();        
float ZFB_DeltaTime();
void  ZFB_SetTargetFPS(); 

typedef enum {
    KEY_NONE = 0, KEY_UP, KEY_DOWN, KEY_LEFT, KEY_RIGHT,
    KEY_W, KEY_S, KEY_A, KEY_D, KEY_SPACE, KEY_ESC, /* … */
} ZFB_Key;

int ZFB_KeyDown(ZFB_Key k);   // true only on the frame the key is pressed
int ZFB_KeyHeld(ZFB_Key k);   // true while key is held
int ZFB_KeyUp(ZFB_Key k);     // true only on release frame

void ZFB_DrawLine();
void ZFB_DrawCircle();
// More Primitive Drawings

void ZFB_DestroyEntity();
void ZFB_SetPosition();
void ZFB_SetVelocity();

void  ZFB_SetAttr();
float ZFB_GetAttr();

void ZFB_BounceOnEdges();
void ZFB_StickToFloor();

int ZFB_Collide();
ZFB_Vector2 ZFB_CollisionResponse();

ZFB_Texture* ZFB_LoadTexturePNG();
void ZFB_UnloadTexture();

int ZFB_SaveState(); 
int ZFB_LoadState();

void ZFB_ShowFPS();         
void ZFB_DrawGrid(); 




```s