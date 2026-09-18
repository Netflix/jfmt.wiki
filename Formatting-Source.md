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
> The examples use the installed `jfmt` command. When using the standalone JAR, replace `jfmt` with `java -jar com.netflix.tools.jfmt-VERSION.jar`.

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
