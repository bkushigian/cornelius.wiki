# PEG Nodes

This page takes a deeper look at the design of PEG nodes, as well as documenting
some potential changes.

PEG nodes are defined in `serializer.peg.PegNode`. `PegNode` itself is abstract
and is extended by:

- `IntLit`: Represent an integer literal
- `BoolLit`: Represent a boolean literal
- `StringLit`: Represent a string literal
- `OpNode`: Represent an operator/function symbol applied to zero or more arguments
  - `Unit`: The type with a single value. This is used as a default value where
    no value can be supplied. For instance, in the code 
    
    ```java
    int x = foo.getInt();
    ```

    the context will store `{x: (phi (isnull? foo) unit (invk->peg (invoke foo
    "getInt" () SOME-HEAP))}`. The `unit` value here encodes the fact that
    `foo.getInt()` might cause a NullPointerException, and the value `x` might
    never be assigned to. If we didn't have to worry about try/catch we wouldn't
    have to worry about this, but in the case of this code:
    
    ```java
    int x = 1;
    try {
        x = foo.getInt();
    } catch (NullPointerException) {
        return x;
    }
    ```

    we need to be able to distinguish between `x` when a NPE is or is not thrown.
    

  - `Void`: Represent the absence of a value (basically just unit). This is used
    as the return value from a `void` method. I've chosen to not reuse `unit`
    for two reasons. First, I'd need to spend a bit of time justifying to myself
    that multiple programs with different semantics couldn't have identical
    representations when `void` and `unit` collide. Second, it makes the output
    a bit more readable.

  - `PhiNode`: The `phi` node represents an if-then-else expression, much like
    Java's `?` ternary operator. `phi` nodes are one of the most frequently used
    nodes since they capture the branching of a program. This includes values of
    local variables, values in the heap, exceptional conditions, etc.

  - `Heap`: A `Heap` is an opnode with two operands: the _heap state_ and the
    _exception status_. Heap state is a list of writes. Exception status is
    bunch of nested `phi` whose conditiosn represent conditions that lead to
    thrown exceptions, and whose branches are the exceptions that are thrown
    when the conditions are met. The default value for heap-state is `0`; the
    default value for exception status is `unit`. There is no reason for these
    particular default values, and I'd be open to changing them in the future.
    
    Both heap state and exception status can be updated by method invocations.
    An invocation is represented as `(invoke recv-obj method-name actuals
    heap)`, and we represent the resulting heap state and exception status of an
    invocation node `INVK` as `(invoke->heap-state INVK)` and
    `(invoke->exception-status INVK)` respectively.

## Future Changes

### Everything is an opnode

Everything, including literals, should be an opnode. To do this I want to remove
the `OpNode` class, have all subclasses extend `PegNode` directly, and move all
`OpNode` functionality directly to `PegNode`. This should simplify code

### Factor different nodes into concrete classes

Nodes like `(invoke ...)`, `(read ...)`, and `(write ...)` should have their own
classes, and we can use this to enforce stronger type checking to ensure
Cornelius isn't outputting garbage programs.
