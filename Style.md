The formatter has one built-in style and does not read project-specific formatting configuration.

| Setting | Behavior |
|---------|----------|
| Block indentation | 4 spaces |
| Continuation indentation | 8 spaces |
| Code lines | No fixed maximum length; breaks are based on Java syntax |
| Javadoc | Wrapped to 80 columns |
| Imports | `import module`, `java.*` and `javax.*`, third-party, then `static` |
| Operators | Placed at the beginning of a continuation line |
| Control statement braces | Required around non-empty bodies |
| Opening braces | Kept on the same line as the declaration or control statement |

Comments that divide imports into groups remain attached to their groups. When such comments are present, the authored order of the groups is preserved rather than moving imports away from the comments that describe them.

## Structural line breaks

A fixed line-length limit cannot distinguish a long name from an expression containing many separate parts. Line breaks are instead inserted at boundaries in Java syntax. This keeps the parts of calls, expressions, and method chains from becoming widely separated without breaking merely because an identifier or literal is long.

A long identifier can therefore remain on one line:

```java
return configurationResolver.resolveInheritedApplicationConfiguration(applicationEnvironment);
```

As an expression gains nested calls, operators, or chain elements, continuation lines expose those boundaries:

```java
downstream.push(SharedSecrets.getJavaUtilCollectionAccess()
        .listFromTrustedArrayNullsAllowed(window));
```

A list may remain on one line, continue onto a second line, or place each element on its own line. A single continuation is used when one break is enough:

```java
invoke(one, two, three, four, five, six,
        seven);
```

List layout is based on normalized syntax, so adding spaces or line breaks does not change that calculation. Authored tables are an exception: two-column argument tables keep their rows and use the 8-space continuation indent. Array tables keep their rows unless the array needs one element per line. Calls to `format` and `printf` use the same argument rules as any other method.

Longer or more structured lists may use one element per line:

```java
ToolDefinition formatter = new ToolDefinition(
        "alternative-formatter",
        "fmt",
        Optional.empty(),
        Optional.of("com.example.formatter"),
        "alternative-formatter",
        Optional.of("1"),
        Set.of("module-source-path"),
        List.of());
```

For nested calls, the outer arguments are separated first. Nested lists do not become vertical merely because the enclosing call breaks:

```java
assertEquals(
        List.of("--module-path", "/path with spaces", "--add-modules", "a,b", "#value"),
        ArgumentFiles.parse(argumentFile));
```

A broken chain keeps optional argument wrapping out of its calls. Factory calls and constructors follow the same rule:

```java
int result = new CommandRunner(ModuleLayer.boot(), tools, new ToolCatalog(List.of()), () -> null)
        .run(commandLine, InputStream.nullInputStream(), new PrintStream(new ByteArrayOutputStream()), new PrintStream(new ByteArrayOutputStream()));
```

Stream, builder, and logging calls follow the same chain rules. Parentheses, casts, array accesses, and field accesses do not hide earlier calls, and constructors count as calls too. Short chains such as `all.get(0).devName()` can stay together when passed as an argument.

Continuation lines in declarations align with the first parameter when that alignment remains practical:

```java
static void someMethod(int anArgument, Object anotherArgument, String yetAnotherArgument,
                       Object andStillAnotherArgument) {}
```

When the first parameter is too far to the right, continuation lines use the standard 8-space continuation indentation:

```java
static <A, B> G<A, B> extraordinarilyLongMethodName(F<A, B> first,
        H<A, I<B>> second) {}
```

## Annotation members

Small annotation member lists stay on one line. When the list spans multiple lines, each named member gets its own line:

```java
@DataSourceDefinition(
        name = "java:comp/MyDS",
        className = "org.postgresql.ds.PGSimpleDataSource",
        url = "jdbc:postgresql://localhost:5432/postgres",
        user = "postgres",
        password = "postgres")
```

## Control statement braces

Braces are added around non-empty `if`, `else`, `for`, `while`, and `do` bodies, even when the body contains only one statement:

```java
if (ready) {
    start();
}
```

This follows the Java code conventions, makes the extent of the controlled body explicit, and prevents a newly added statement from accidentally falling outside it. Empty statement bodies and `else if` chains are left in their conventional forms.

## Comments

Javadoc prose is wrapped to 80 columns. Existing wrapping that already fits is preserved, as are words, inline tags such as `{@link}`, and preformatted content. These elements may extend beyond column 80.

Line and block comments are not reflowed, preserving deliberately arranged lists, diagrams, or code.
