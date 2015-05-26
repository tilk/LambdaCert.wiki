* Object field writing: exceptions thrown on all access errors (instead of returning undefined on some of them).
* Getters and setters: simplified the syntax (no obj[fld,arg] and obj[fld=val,arg]), moved the handling of argument objects to the desugaring function.
* Assignment operator: removed, together with the value heap. The only heap is now the object heap.
* Comparison operators: made closures incomparable.
* Added a new "empty" value as a representation of an empty completion value.
* Added a second semicolon, which models handling of the empty completion value by JS.
* The set_obj_attr operator now does not allow to unseal an object or change the prototype of a sealed object.
* Reading attributes of nonexistent fields now hard-fails instead of returning undefined.
* Fields created by writing attributes now writable, enumerable and configurable by default.
* Added an "internal property storage" to objects, for storing arbitrary implementation-defined attributes.
* Primitive values are no longer object attributes; they are now an (optional) internal property.
* Applying a function object now gives a "self" pointer to the function.
* The #code object attribute can now either be a function or be undefined.