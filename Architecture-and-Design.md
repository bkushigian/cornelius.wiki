This page discusses the Cornelius' basic architecture and design.

## Architecture
Cornelius has two separate phases: _PEG Translation_ and _Equality Saturation_.
PEG Translation is analogous compilation while Equality Saturation is
responsible for running the rewrite system inside of an e-graph until all no
more rewrites can be fired.

These two different phases are logically separated into the PEG Translator
component and the Cornelius Engine component.

### PEG Translator
The **PEG Translator**, or just the Translator, is basically a
compiler/transpiler from Java to the PEG language. The Translator takes as input
some Java source code, as well as some mutants of that Java source, and produces
PEG representations of the original code and of the mutants. The Translator is
additionally responsible for keeping track of metadata, such as which PEGs
correspond to which mutants and which mutants belong to which method
