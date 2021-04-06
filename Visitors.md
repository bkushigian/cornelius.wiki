# Visitors

This page discusses the Visitors that Cornelius uses to traverse the Java AST.

## PegClassVisitor
This poorly named visitor runs a prepass on a class to collect metadata.
Currently it only collects field names and returns them as a `ClassVisitResult`.

## PegStmtVisitor
This class is responsible for visiting the statements of a Java method and
translating them into `PegNode`s. The `visit` methods expect a `PegContext` as
an argument and return an `ExpressionResult`, which is just a `PegNode` and a
`PegContext` wrapped together. The `PegNode` in the `ExpressionResult`
represents the possible returned values, and the `PegContext` represents the
state after the visited statement finishes 'executing' (I'm quoting this because
there is no actual execution happening here).

## PegExprVisitor
This class is responsible for visiting the expressions and is called into from
the `PegStmtVisitor`. Like the `PegStmtVisitor`, each `visit` method expects a
`PegContext` as an argument and returns an `ExpressionResult`. The `PegNode`
wrapped by the `ExpressionResult` represents the value of the visited expression,
and the `PegContext` wrapped by the `ExpressionResult` represents the state after
the visited expression finishes 'executing'.


