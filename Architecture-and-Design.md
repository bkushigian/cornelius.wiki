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
The entry point to the PEG Translator is implemented in the
`serializer.peg.PegTranslator` class. This class has the following API:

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

The design of the PEG Translator relies on a number of different ideas, such as
the notion of a PEG node, the notion of a Context, etc. The following
subsections each describe one of these concepts and point to the location in the
source that implements it. I'm deferring implementation details to an
implementation section (TODO).

### The PEG Node
The PEG node is central to translation, since this describes the target format
for the translator to output. A PEG node can be thought of as a symbol applied
to zero or more arguments. For instance, the program `a + a` can be represented
as the `+` symbol applied to two arguments `a` and `a`, and lexically would be
represented as `(+ a a)`. However, PEG nodes aren't just s-expressions: they also
_deduplicate_ repeated identical values. In this case, both copies of `a` would
be identical, so instead of `(+ a a)` being a tree it would actually be a two node
directed graph with ordered edges (that is, a first edge and a second edge). This
leads to great space and time savings when used by an e-graph!

PEG nodes are implemented in `serializer.peg.PegNode`.

Here are a few important PEG nodes:
* **Phi nodes:** A **phi** node is a ternary symbol `phi` of the form `(phi COND
  THEN ELSE)`, and should be thought of as an if-then-else expression.

* **Heap nodes:** A **heap** node is a binary symbol `heap` of the form `(heap
  HEAP-STATE EXCEPTION-STATUS)`. The `HEAP-STATE` is a description of the
  current heap, tracking things like field writes, method invocations, etc. This
  is an _approximation_ of the heap. We don't guarantee that identical heaps are
  identical, only that different heaps cannot be rewritten to one another.
  
  The `EXCEPTION-STATUS` is a description of exceptional behavior that may have
  happened. This includes possible throw statements, possible
  `NullPointerException`s, etc.

### The Context
Each program point has some configuration of local variables. These may change
over time, and may depend on control flow. To store the value of local variables
at a particular program point we use a Context. A Context is essentially a map
from local variable names to the PEG node that is associated with them at the
given program point.
