Introduction
============

R modules are adapted from [Python][] (without being a 1:1 copy) and also take some inspiration from the [node.js module system][node.js].

Unlike in C# or Java, R modules don’t have a project root or root namespace; instead, imports are always relative to the current module (= the one invoking `import`). For a discussion of why this is, see comments on #12.

Python’s support for relative imports started with [PEP 328][], and is only supported for the `from … import …` syntax. By contrast, node.js imports are always relative, same as R imports. For these reasons, this part of the specification more closely mirrors node.js than Python – including, but only incidentally, the import syntax.


Implementation
==============

File encoding
-------------

The only supported file encoding is UTF-8 without BOM. In the future, modules could support explicit encoding declarations similar to Python’s modules. This is notably different from default R source files (and packages), which have no standard encoding, and no way of specifying one, either, and are thus limited to a conservative character set not exceeding one byte.

[Python]: https://docs.python.org/2/tutorial/modules.html
[node.js]: http://nodejs.org/api/modules.html
[PEP 328]: http://legacy.python.org/dev/peps/pep-0328/