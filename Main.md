These are the macros, functions, and enums that make up motus

some style things:
- all caps denote enums, enum values, or macros
- a capital E before a macro name denotes an enum type

```C
MOVPOS; // defined as a float, though should only ever be interpreted as either an integer or UNCHANGED as non integer values are considered special by motus standard functions
UNCHANGED; // defined as -0.5, a value for MOVPOS types that denotes the modifying coord value as not being changed
EDIRECTION; //define as enum DIRECTION

enum DIRECTION { // an enum of the 8 cardinal directions
  DTOPLEFT=1, DTOPMID=2, DTOPRIGHT=3,
  DMIDLEFT=4, DNONE=0,   DMIDRIGHT=5,
  DBOTLEFT=6, DBOTMID=7, DBOTRIGHT=8,
  DERROR=-1
};

struct coord {int x, y;}; // a position on the I^2 coordinate plane
struct bound {struct coord min, max;}; // a bound for use in bound functions

int mov(struct coord *target, MOVPOS x, MOVPOS y); // sets the position of target to {x, y} if x/y is set to UNCHANGED do not change targets x/y
int sld(struct coord *target, MOVPOS x, MOVPOS y); // adds to the position of target {x, y} if x/y is set to UNCHANGED do not change targets x/y
EDIRECTION direction(int x, int y); // returns a direction from an x, y
EDIRECTION constrain(struct coord *target, struct bound bounds); // if any element of target is not inside the area of bounds move it so that it is and return the direction of excess
EDIRECTION movb(struct coord *target, MOVPOS x, MOVPOS y, struct bound bounds); // mov by {x,y} and then return the constrain by bounds
EDIRECTION sldb(struct coord *target, MOVPOS x, MOVPOS y, struct bound bounds); // sld by {x,y} and then return the constraint by bounds
```