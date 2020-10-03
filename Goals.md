## High-level design goals
### Obvious goals
* Fast - Who doesn't want a fast language?
* High-level expressiveness - we want to think about our program in high-level and abstract ways.
* Interop with C (NOT C++) - C is the way we interact with the kernel, so we at least need this.
### Less obvious goals
* Reduce the usage of English - many languages use English words for various things (new, delete, struct, class, using, etc.). Can we reduce number of times this is done by replacing these words with symbols?
### Personal goals
* Don't rely on the c runtime library - I'm a crazy person that likes to do things from scratch. 