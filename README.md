# `cpp-y3`
Third-year C++ practical work, split into `TP1`, `TP2`, and `TP3`. The first folder is closer to standalone exercises, while the later ones move into more structured class-based code with headers, implementation files, and test launchers.  
`TP3` is the most "project-like" part : it has a `Makefile`, class files, and several targets for compiling specific tests. The style is classic C++ coursework : one concept per class, one tiny launcher per test, and a lot of manual build wiring, with some I/O sprinkled in.  
Useful starting point :
```bash
cd TP3
make <target-name>
```
The exact target depends on the class/test you want to run, so checking the `Makefile` first is the move.
