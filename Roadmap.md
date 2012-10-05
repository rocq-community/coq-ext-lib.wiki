At the moment, this library is mostly growing organically within the realm of Harvard University's Maxwell Dworkin 309, predominantly by the students of Greg Morrisett. The roadmap for things:

# Version 0.2 (coming soon)
- Re-organization of the library structure
  - Structures contains interfaces
  - Data contains implementations
  - Tactics contains tactics for generic reasoning.
  - Programming contains type classes for "standard/natural" uses of data types
    - These are all defined on top of the core library so that they do not have to be
      used to make use of the core library.

# Version 0.0
- Pretty much unstructured commits and combining several previous projects
- The structure to the library is to separate reasoning and computation (this is for the sake of computational efficiency).
  - Type classes are used to connect implementations and reasoning principles.
- Components
  - Facilities for nicer reasoning about boolean functions.
  - Sketch of a library of Monads
    - This includes reasoning principles.
  - Sketch of some collections, (finite) maps, (finite) sets, graphs
