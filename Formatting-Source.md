From a `ja` project, format the source modules selected by the current directory:

```sh
ja fmt
```

To format specific files, pass them to `jfmt`:

```sh
jfmt File.java AnotherFile.java
```

The command rewrites the files in place. It also orders imports and removes unused imports.

> [!TIP]
> The examples use the installed `jfmt` command. For the standalone JAR, use one of the [launch commands below](#standalone-jar), which include the required javac exports.

## Check formatting

Use `--check` in CI or before committing to find files that would be changed without rewriting them:

```sh
jfmt --check File.java AnotherFile.java
```

The command reports each file that needs formatting and exits with a non-zero status if it finds any.

## Format standard input

Use `-` to read UTF-8 source from standard input and write the formatted source to standard output:

```sh
jfmt -
```

This form is useful for editor integration and shell pipelines. It does not perform type-aware import normalization because standard input has no source-path identity.

## Format modules

Use `--module-source-path` to discover and format Java files by module instead of listing each file:

```sh
jfmt --module-source-path src
jfmt --module-source-path 'src/*/main/java'
jfmt --module-source-path com.example.application=src/application
```

The option accepts the same path forms as `javac`:

- `src` finds modules in immediate subdirectories of `src`.
- `'src/*/main/java'` substitutes each module name for `*`. Quote the pattern to prevent the shell from expanding it.
- `com.example.application=src/application` assigns a source directory to a specific module.

Without `--module`, every module found on the module source path is formatted. Use `-m` or `--module` to select particular modules:

```sh
jfmt --module-source-path src -m com.example.application
jfmt --module-source-path src --module com.example.application,com.example.library
```

`--module-source-path` may be repeated and combined with explicit files or `--check`. A later `-m` or `--module` option replaces an earlier module selection.

## Standalone JAR

Download the JAR from [Maven Central](https://central.sonatype.com/artifact/com.netflix/com.netflix.tools.jfmt) and use a standard JDK 25 or later. Replace `VERSION` with the version you downloaded.

The formatter uses javac's internal packages. When launching it directly, export those packages to `ALL-UNNAMED`:

```sh
java \
    --add-exports jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED \
    --add-exports jdk.compiler/com.sun.tools.javac.code=ALL-UNNAMED \
    --add-exports jdk.compiler/com.sun.tools.javac.file=ALL-UNNAMED \
    --add-exports jdk.compiler/com.sun.tools.javac.model=ALL-UNNAMED \
    --add-exports jdk.compiler/com.sun.tools.javac.parser=ALL-UNNAMED \
    --add-exports jdk.compiler/com.sun.tools.javac.tree=ALL-UNNAMED \
    --add-exports jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED \
    -jar com.netflix.tools.jfmt-VERSION.jar File.java
```

For a module-path launch, export them to the named module instead:

```sh
java \
    --add-exports jdk.compiler/com.sun.tools.javac.api=com.netflix.tools.jfmt \
    --add-exports jdk.compiler/com.sun.tools.javac.code=com.netflix.tools.jfmt \
    --add-exports jdk.compiler/com.sun.tools.javac.file=com.netflix.tools.jfmt \
    --add-exports jdk.compiler/com.sun.tools.javac.model=com.netflix.tools.jfmt \
    --add-exports jdk.compiler/com.sun.tools.javac.parser=com.netflix.tools.jfmt \
    --add-exports jdk.compiler/com.sun.tools.javac.tree=com.netflix.tools.jfmt \
    --add-exports jdk.compiler/com.sun.tools.javac.util=com.netflix.tools.jfmt \
    --module-path com.netflix.tools.jfmt-VERSION.jar \
    --module com.netflix.tools.jfmt File.java
```

The installed `jfmt` launcher and `ja fmt` supply these exports automatically; they do not need extra flags.
