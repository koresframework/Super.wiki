Super supports both function call serialization and function body serialization.

### Function calls

Function calls are easy to serialize, they just use a `type` or `field` and points to a `function signature`:

```java
public static void main(String[] args) {
    Super.FunctionCall functionCall = Super.newFunctionCall()
            .type("DatabaseService")
            .functionName("save")
            .parameters(TypeMatcher.anyType())
            .returnType(TypeMatcher.anyType())
}
```

### Function body

Function bodies are a bit harder to serialize, given the nature that they are just a sequence of bytecodes operating in a specific context, and they are not as simple as they look, for example, you could declare anonymous type, lambda bodies (which generate functions with body too), so to achieve that, Super provides different ways of serializing function bodies while still achieving static dispatch, and providing almost zero overhead function execution, see the examples below.

**TODO**