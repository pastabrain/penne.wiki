PenneElements are to be placed on a PenneCanvas for displaying. The `PenneElement` struct acts as a 'super-struct' for which to derive new elements from (see `PenneString`). Create derived or sub-structs as follows:

```c
struct MyPenneElement {
    PENNE_ELEMENT_BASE_MEMBERS
    ... additional fields ...
};
```

During preprocessing, `PENNE_ELEMENT_BASE_MEMBERS` is expanded into:
```c
int xpos; // X Position
int ypos; // Y Position
bool visible; // Visible or not
PenneCanvas* canvas; // Canvas on which this will be displayed
void (*draw)(PenneElement* e, WINDOW* window); // Called when drawing
void (*on_destroy)(PenneElement* e); // Called when destroying the canvas
```

The 'superstruct' `PenneElement` features 256 bytes (`PENNE_EXTRA_ELEMENT_SPACE`, can be redefined) of extra space for derived structs to add extra fields.

PenneElement has the following base functions:
```c
PenneElement* PenneElement_new(PenneCanvas* c, int xpos, int ypos);
void PenneElement_move(PenneElement* e, int nx, int ny);
void PenneElement_draw(PenneElement* e, WINDOW* window);
void PenneElement_destroy(PenneElement* e);
```

The function pointers for `draw` and `destroy` can be reassigned as follows:
```c
MyElement* MyElement_new(PenneCanvas* c, int x, int y)
{
    MyElement* me = PenneElement_new(c, x, y);
    me->draw = MyElement_draw;
    me->destroy = MyElement_destroy;
}

void MyElement_draw(MyElement* me, WINDOW* win)
{
    mvwprintw(win, me->ypos, me->xpos, "640x480 16 colours, that's what God said")
}
```