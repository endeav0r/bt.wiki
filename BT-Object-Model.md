# Why the Binary Toolkit Object Model

To understand Binary Toolkit's Object Model, perhaps some discussion of why Binary Toolkit is written in C will help first.

## Why C to begin with?

There are some positives, and negatives, to writing a framework of this side in C.

Positives:

  * The creation, deletion, copying, modification, and all manual-memory operations in C are very plain and explicit.
  * C is a simple language.
  * Debugging is relatively straight-forward, as C translates very, very well to assembly.
  * Working with assembly in C is very easy.
  * There are a wealth of libraries available in C for disassembly.
  * Tight-loops can be easily optimized.
  * Most scripting languages have native C APIs available, and moving from a C library to a scripting library is *usually* straightforward.

Negatives:

  * Programming in C is like picking up two loaded guns, pointing them at your feet, running a 5k as fast as you, can pretending like there are no holes in your feet.
  * The C Standard Library does not include basic data structures, and creating the same data structure repeatedly leads to code repetition, difficulties in maintenances, and bugs.
  * There are a wealth of libraries available in C++, which are not available in C.
  * C programmers have an obsession with optimization, and make terrible life-decisions.

## Goals of the Object Model

Binary Toolkit's Object Model aims to keep memory management explicit, provide containers and a means for managing  and abstracting memory above `malloc`/`free`, ease the burden of working with complex data, and allow for complex logic in a language where complex language is a short road to segmentation faults. Binary Toolkit's Object Model also allows us to extend objects as needed in a decently-performant manner, perform deep-copies of complex objects at will, work with data in a mostly-performant manner, and focus on the logic, instead of the memory-management.

This requires belief in some principles, and adherence to some rules.

Beliefs:

  * Fast is good. Safe is better than fast.
  * Clever is bad. More unclever code is better than less clever code.
  * Binary Toolkit will not run on memory-constrained systems. It is OK to copy data.
  * Extra work outside of tight loops does not matter. Extra work inside of tight-loops matters sometimes.
  * Code is made faster by understanding the algorithmic complexity of our work, and not by speeding up operations not related to the complexity.

Rules:

  * Objects are instantiated through their constructors.
  * Object-generic functions, such as copying and deleting, are performed through object-generic functions, such as `ODEL`, `OCOPY`, `OCMP`, and `OTAGS`.
  * Containers own their objects, and we do not share objects between containers, we copy objects between containers.
  * If we need to track or contain data, we place it in an object. If a suitable object does not exist, we create one. We do not track data outside of objects.

These beliefs and rules allow us to work quickly, and create complex logic in C.

# The Object Model

The object model consists of five basic properties.

### Property 1: `struct object_header`

    struct object_header {
        const struct object_vtable * vtable;
        struct tags * tags;
    };

`struct object_header` is the first element in every object. It is never touched directly.

### Property 2: `struct object_vtable`

    struct object_vtable {
        void (* delete) (void *);
        void * (* copy) (const void *);
        int (* cmp) (const void *, const void *);
    };

The `struct object_vtable` defines the generic functions required to be implemented by objects. **For all objects, `delete` and `copy` will be implemented**. For objects which will be placed in containers which require the ordering of objects, such as `tree`, `cmp` will be implemented.

### Property 3: The object functions

There are five basic object functions:

    void          object_init   (void * obj, const struct object_vtable * vtable);
    void          object_delete (void * obj);
    void *        object_copy   (const void * obj);
    int           object_cmp    (const void * lhs, const void * rhs);
    struct tags * object_tags   (void * obj);

`object_init` takes a pointer to an allocated object, a pointer to the vtable for that object, and initializes the object.
`object_delete` takes a pointer to an object and frees that object.
`object_copy` takes a pointer to an object and copies the object.
`object_cmp` takes a pointer to two objects and compares them. The `cmp` method must be implemented in the vtable for objects which have `object_cmp` called over them.
`object_tags` takes a pointer to an object and returns a special object, a `tags` object, which can be associated at runtime with any object.

`object_delete`, `object_copy`, `object_cmp`, and `object_tags` are almost always used by their short-hand versions, `ODEL`, `OCOPY`, `OCMP`, and `OTAGS`.

### Property 3: Tags

Often times in analysis, analytical properties need to be attached to objects. For example, given a graph of instructions we wish to perform Static Single Assignment over, we may wish to apply some unique marker to variables of identical identifiers when new assignments are given to those variables. Tags make this possible.