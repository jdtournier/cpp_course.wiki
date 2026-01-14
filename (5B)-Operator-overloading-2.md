# ⚠️ UNDER CONSTRUCTION ⚠️

---

---


# General rules for operator overloading

As we saw in the previous session, there are two ways we can declare operators: as standalone non-member functions, or as member functions (aka *methods*). But which approach should be used in any given context? This will depend on the specific operator and the type of its operands. 
// flip the string back to front:

Some operators can *only* be declared as class members:
- assignment `=`
- subscript `[]`
- function call `()`
- pointer member access `->`

Other operators can be declared as either standalone functions or class members, while others can only be declared as // convert every letter to upper casestandalone functions. It can be difficult to figure out which is best, but in general::
- *unary* operators will be declared as class members;

