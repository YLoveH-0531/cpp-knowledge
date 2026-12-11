# const

<!-- STAGING 2026-12-07: the const-specific parts of pointer-reference-const.md, moved here unchanged on request, so that the author can decide whether to keep them. const on pointers and references stays in pointer-reference-const.md. Not reviewed; headings and source tags are provisional. -->

## What

### v. const

<!-- Moved from pointer-reference-const.md, What v (original lines 108, 113, 115). 【你的材料】P02-04 (Const; KEY POINT); C-14. 【外部补充】[dcl.type.cv]/4, [dcl.stc]/11 -->

- **A const object**, such as `const int ci = 3;`. It must not be modified during its lifetime, except for its `mutable` members. Modifying it is undefined behavior, even if a `const_cast` has removed the `const` first ([dcl.type.cv]/4).

A const object must be initialized, because it cannot be assigned to afterwards: `const int ci;` is an error. The rules for class types (`const std::string s;` compiles, `const int x;` does not) are in [01-initialization-basics.md](../02-class-object-oop/01-object-foundation/01-initialization/01-initialization-basics.md), section 2.2.

A data member declared `mutable` is exempt from the constness of its object ([dcl.stc]/11). This does not contradict `const`: the class author decides which members are exempt. Details: N3 (planned).

## Relation

### ii. Connection

<!-- Moved from pointer-reference-const.md, Relation ii (original lines 271 and 272), and on 2026-12-11 the Class basics (N3) bullet. -->

**See also:**

- [01-initialization-basics.md](../02-class-object-oop/01-object-foundation/01-initialization/01-initialization-basics.md): which `const` objects may be default-initialized.
- [storage-class-specifiers-and-linkage.md](../07-language-mechanics/storage-class-specifiers-and-linkage.md): `mutable` members, and the internal linkage of a `const` variable at namespace scope.
- Class basics (planned, N3): `const` member functions, `this` and `mutable`.
- [pointer-reference-const.md](pointer-reference-const.md): `const` on pointers and references, which stays there: the const access path, top-level and low-level const, qualification conversions.

## Reference

<!-- Composed from the fragments cut out of original line 412 (the [dcl.stc] link, "const object", "`mutable`"). -->

- C++ standard (N3337, the C++11 draft), by claim:
  - [dcl.type.cv](https://timsong-cpp.github.io/cppwp/n3337/dcl.type.cv), [dcl.stc](https://timsong-cpp.github.io/cppwp/n3337/dcl.stc): const object; `mutable`
