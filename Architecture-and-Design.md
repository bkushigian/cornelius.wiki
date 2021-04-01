This page discusses the Cornelius' basic architecture and design.

## Architecture
Cornelius has two separate phases: _PEG Translation_ and _Equality Saturation_.
PEG Translation is analogous compilation while Equality Saturation is
responsible for running the rewrite system inside of an e-graph until all no
more rewrites can be fired.

These two different phases are logically separated into the PEG Translator
component and the Cornelius Engine component. Additionally, there is some CLI
infrastructure.

### PEG Translator
The **PEG Translator**, or just the Translator, is basically a
compiler/transpiler from Java to the PEG language. The Translator takes as input
some Java source code, as well as some mutants of that Java source, and produces
PEG representations of the original code and of the mutants. The Translator is
additionally responsible for keeping track of metadata, such as which PEGs
correspond to which mutants and which mutants belong to which method, which is
captured by the notion of a subject. A **subject** is an original method along
with the mutants of the original method. The Cornelius Engine runs on subjects.

### Cornelius Engine
After the Translator has translated a subject's Java source for a method and
that method's mutants PEGs the Engine is responsible for trying to detect
equivalences within each subject. The main components of the Engine are

1. A rewrite system
2. An egraph that will run the rewrite system on the provided subject/subjects.

### CLI
The CLI adds some basic logic to allow invocation from the command line.

## Design
The Translator is written in Java and uses the
[JavaParser](https://javaparser.org/) library to reason about Java ASTs.

The Engine relies on the [egg](https://www.mwillsey.com/papers/egg) framework, a
fast e-graph implementation written in Rust. As such, the Engine itself is also
written in Rust.

### PEG Translator
The PEG translator is implemented in the `serializer.peg.PegTranslator` class. This
class has the following API:

```java
public class PegTranslator {
    public Map<String, PegNode> translate(CompilationUnit);

    public PegNode translate(CompilationUnit, String);

    public PegNode translate(MethodDeclaration, ClassVisitorResult);

}
```

- The `translate(CompilationUnit)` takes a single `CompilationUnit`, produced by
  JavaParser, visits and translates each method, and returns a map from method
  names to the resulting `PegNode`s produced by translation for the respective
  method

- The `translate(CompilationUnit, String)` only translates the method identified
  by the `String`. For `CompilationUnit cu` and `String methodName`,
  `translate(cu, methodName)` is functionally equivalent to
  `translate(cu).get(methodName)` when translation is successful and the string
  is a valid method name. In case translation fails or the method name is
  invalid/doesn't correspond to a translated method, the
  `translate(CompilationUnit, String)` method returns a `unit` PEG.

- The `translate(MethodDeclaration, ClassVisitorResult)` translates a given
  `MethodDeclaration`. A `ClassVisitorResult` is produced by a prepass to
  collect names of fields defined in a `CompilationUnit`.
  
The Translator visits the AST produced by JavaParser using the visitor pattern.
This is implemented in the `serializer.peg.PegStmtVisitor` and
`serializer.peg.PegExprVisitor` classes.

### The PegNode Class
This is the Java representation of the PEG language. This is all contained in
the `serializer.peg.PegNode` class. There are literals, such as `StringLit`,
`BoolLit`, and `IntLit`, and opnodes, all extending the `OpNode` class.

None of the constructors should be accessed directly. Rather, there are a series
of static methods, such as `opnode(...)`, `heap(...)`, `phi(...)`,
`intLit(...)`, etc, that build these as needed. While we can think of these
roughly as nodes in an AST, behind the scenes there is some memoization logic,
called _deduplication_, that prevents duplicate versions of an identical node.
Deduplication is especially important for writing these to file; without it
there is exponential blowup in the size of a PEG.

### The StmtVisitor Class
