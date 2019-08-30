# GUI/Windowing Library

All functions are prefixed with *Gui*, for example
*GuiCreateWindow* or *GuiDestroyWindow*.

Create and Destroy are the terms used for the creation and destruction
of GUI elements.

The GUI sub-system should be implemented into a seperate codebase
and compiled down into a static library. It should be implemented
in such a way that it's mostly indipendent from the rest of the codebase.

It should be encouraged to modify data via functions as opposed to directly
modifying the structs.

Below is an example of the structure we'll use for the codebase
for the GUI/Windowing library.

```
    gui.c                       base implementation
    gui.h                 
    gui_gl1.c                   renderer
    gui_screen.c
    gui_window.c
    widgets/widget_label.h
    widgets/widget_checkbox.h
    widgets/widget_listbox.h
    widgets/widget_textbox.h
    widgets/widget_button.h
```

Some basic types.

```c
typedef void* GuiRefPtr;
```

## Screen

A screen is the container for all of the objects, such as Windows etc.
that will be displayed.

```c
typedef struct GuiScreen {
    GuiWindow* windows;
    unsigned int num_windows;
} GuiScreen;
```

### Functions

```c
void GuiDrawScreen(GuiScreen* screen) {
    for(unsigned int i = 0; i < screen->num_windows; ++i) {
        GuiDrawWindow(screen->windows[i]);
    }
}
```

## Objects

All objects should use a base GuiObject struct which can be
used to identify the properties of any objects.

```c
typedef struct GuiObject {
    unsigned int        type;
    int                 x, y;
    int                 w, h;
    const GuiObject*    parent;
} GuiObject;

typedef struct GuiExampleWidget {
    GuiObject   obj; /* always required */
    char        label[256];
} GuiExampleWidget;
```

```
    GuiScreen -
              |-- GuiWindow
              | |-- GuiObject
              | |-- GuiObject
              |-- GuiWindow
```

### Functions

```c
void GuiSetObjectType(GuiObject* obj, unsigned int type);
void GuiSetObjectSize(GuiObject* obj, int w, int h);
void GuiSetObjectPosition(GuiObject* obj, int x, int y);
void GuiSetObjectParent(GuiObject* obj, const GuiObject *parent);

unsigned int GuiGetObjectType(const GuiObject *obj);
void GuiGetObjectSize(const GuiObject *obj, int *w, int *h);
void GuiGetObjectPosition(const GuiObject *obj, int *w, int *y);
```

### Window

```c

typedef struct GuiWindowWidget {
    GuiObject obj;
    
} GuiWindowWidget;

```

----

## PSEUDO CODE

```c

GuiScreen* main_screen;

void CreateInterface(void) {
    /* create the screen container */
    main_screen = GuiCreateScreen(0, 0, 640, 480);

    /* set the current screen */
    GuiSetScreen(main_screen);
    
    /* create a new window as a child to main_screen */
    GuiWindow* main_window = GuiCreateWindow(main_screen, "My Window", 0, 0, 256, 256);
   
    GuiButtonWidget* button = GuiCreateButton(main_window, "Test Button", 10, 10, ButtonCallbackFunc);
    GuiLabelWidget* label = GuiGetButtonLabel(button);
    GuiSetLabel(label, "Hello World!");
    
    /* attach the label to the main_window directly */
    GuiSetObjectParent(label, main_window);
    GetSetObjectPosition(label, 30, 50);
    
}

void DrawFunc(void) {
    GuiDraw();
}

void Shutdown(void) {
    /* destroy screen and all it's children */
    GuiDestroyScreen(main_screen);
}

```
