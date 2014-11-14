## Introduction

R modules are adapted from [Python][] (without being a 1:1 copy), and also take
some inspiration from the [node.js module system][node.js].

Unlike in C# or Java, R modules don’t have a project root or root namespace;
instead, imports are always relative to the current module (= the one invoking
`import`). For a discussion of why this is, see comments on [#12: “import from
folder not working”][#12].

Python’s support for relative imports started with [PEP 328][], and is only
supported for the `from … import …` syntax. By contrast, node.js imports are
always relative, same as R imports. For these reasons, this part of the
specification more closely mirrors node.js than Python – including, but only
incidentally, the import syntax.


## Implementation

### Attaching

Providing the `attach = TRUE` argument causes the imported module to be attached
*locally*. This is in contrast to normal calls to `base::attach`, which cause an
environment to be accessible from everywhere.

Local attachment is implemented by inserting the module environment into the
calling environment’s `parent.env` chain. After `import(…, attach = TRUE)` is
called, `parent.env(environment())` refers to the imported module.

If `attach` is a list of names instead of a `TRUE` or `FALSE`, only those names
are imported *and* attached. If the list contains names not available in the
module, an error is raised.

If `attach = FALSE`, the module will not be attached. However, when the module
contains operators, the default behaviour is to export the *operators* since
they are otherwise not meaningfully usable in the calling code. This behaviour
can be controlled with the `attach_operators` argument.

### File encoding

The only supported file encoding is UTF-8 without BOM. In the future, modules
could support explicit encoding declarations similar to Python’s modules. This
is notably different from default R source files (and packages), which have no
standard encoding, and no way of specifying one, either, and are thus limited to
a conservative character set not exceeding one byte.

[#12]: ../issues/12
[Python]: https://docs.python.org/2/tutorial/modules.html
[node.js]: http://nodejs.org/api/modules.html
[PEP 328]: http://legacy.python.org/dev/peps/pep-0328/
