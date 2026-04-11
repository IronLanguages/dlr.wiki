# DLR Execution Pipeline

This note describes the execution path from host-facing source objects to runnable code in the DLR.

It focuses on the shared DLR pipeline, not on any one language parser. The important boundary is that parsing is language-specific, while much of the hosting, scope management, expression execution, interpreter support, and code generation infrastructure is shared.

## High-Level Flow

At a high level, the path is:

```text
Host
  -> ScriptRuntime / ScriptEngine
  -> ScriptSource
  -> SourceUnit
  -> LanguageContext.CompileSourceCode(...)
  -> ScriptCode
  -> CompiledCode or direct execution
  -> Run(Scope)
  -> language-specific executable form
     -> interpreted LightLambda / Interpreter
     or compiled delegate / emitted IL
```

The DLR provides the framework around this path, but the language implementation decides what `CompileSourceCode` means and what concrete `ScriptCode` subclass gets returned.

## Phase 1: Host Creates A Script Source

The usual host entry point is `ScriptRuntime` and `ScriptEngine` in `Microsoft.Scripting.Hosting`.

Common host flows are:

- `ScriptEngine.CreateScriptSourceFromString(...)`
- `ScriptEngine.CreateScriptSourceFromFile(...)`
- `ScriptEngine.Execute(...)`

`ScriptEngine` turns user input into a `ScriptSource`, which is the hosting API wrapper around `SourceUnit`.

The split is deliberate:

- `ScriptSource` is the host-facing object.
- `SourceUnit` is the core runtime representation of source text plus language binding, path, kind, and line mapping.

## Phase 2: SourceUnit Binds Text To A Language

`SourceUnit` packages:

- the `LanguageContext` that owns the source;
- the `TextContentProvider` used to read the content;
- path and `SourceCodeKind` metadata;
- parse-result and line-mapping state.

At this point, the DLR has not parsed anything yet. `SourceUnit` is the object passed into the language implementation for parsing and compilation.

## Phase 3: LanguageContext Compiles The Source

The critical abstraction point is `LanguageContext.CompileSourceCode(SourceUnit, CompilerOptions, ErrorSink)`.

This method is abstract. That means:

- the DLR does not define a universal parser;
- each language decides how to tokenize, parse, bind, and lower its source;
- each language decides what concrete `ScriptCode` object to return.

This is the boundary between DLR framework code and language-specific compiler code.

In practice, the language compiler usually does some combination of:

- parse source text into a language AST;
- bind names and scopes;
- lower the language AST into expression trees, light-expression trees, or another executable representation;
- produce a `ScriptCode` instance that knows how to execute the result.

## Phase 4: ScriptCode Becomes The Reusable Execution Unit

`ScriptCode` is the DLR abstraction for compiled code bound to a `LanguageContext` but not to a particular `Scope`.

Its role is simple and important:

- keep the association with the originating `SourceUnit`;
- create a default scope if needed;
- expose `Run()` and `Run(Scope)`.

This is the point where compilation stops and execution begins.

The host-facing wrapper for `ScriptCode` is `CompiledCode`.

That gives two common patterns:

- execute source directly: `ScriptSource.Execute(...)` compiles and runs in one flow;
- compile once and reuse: `ScriptSource.Compile()` returns `CompiledCode`, which can be executed repeatedly against one or more scopes.

## Phase 5: Scope Selection

Execution always happens against a DLR `Scope`, either explicitly provided or created by the language.

Important points:

- `ScriptSource.Execute(scope)` runs against an existing scope;
- `CompiledCode.Execute(scope)` does the same for precompiled code;
- `ScriptCode.Run()` creates a scope through the owning `LanguageContext`;
- `ScriptCode.Run(Scope)` is the core execution contract.

This separation allows the same compiled code to be reused in different environments.

## Phase 6: Execution Backend Is Language-Defined, But Shared Helpers Exist

Once `ScriptCode.Run(Scope)` is called, the language chooses how execution actually happens.

The DLR supports several broad execution styles:

- direct compiled delegates from expression trees;
- interpreted execution through the light interpreter;
- dynamically emitted IL and generated assemblies;
- hybrid models that begin interpreted and later compile.

The DLR does not require every language to use the same backend, but `Microsoft.Dynamic` provides shared machinery for the common ones.

## Interpreter Path

One important backend is the light interpreter in `Microsoft.Dynamic/Interpreter`.

The typical shared path is:

```text
LambdaExpression or LightLambdaExpression
  -> LightCompiler
  -> InstructionList / Interpreter
  -> LightDelegateCreator
  -> LightLambda
  -> InterpretedFrame
  -> Interpreter.Run(frame)
```

### What happens on this path

- `LightCompiler` walks the expression tree and emits DLR interpreter instructions.
- It packages those instructions, labels, locals, handlers, and debug info into an `Interpreter`.
- `LightDelegateCreator` wraps the interpreter and can either create an interpreted delegate immediately or later compile it to a normal CLR delegate.
- `LightLambda` is the runtime object that dispatches calls through the interpreter until the adaptive compilation threshold is reached.
- `InterpretedFrame` stores locals, evaluation stack, closures, continuations, and interpreted stack-trace information.
- `Interpreter.Run` executes the instruction array and handles exception dispatch for interpreted code.

### Adaptive compilation

The light interpreter is not necessarily permanently interpreted.

`LightLambda` supports adaptive compilation:

- initial executions can run through the interpreter;
- after the configured threshold, `LightDelegateCreator` compiles the lambda to a CLR delegate;
- later invocations can use the compiled form.

This gives the DLR a middle ground between fast startup and better steady-state performance.

## Compiled Delegate Path

Another common path is to compile expression trees directly to CLR delegates.

Relevant helpers live in `Microsoft.Dynamic/Generation`, especially `CompilerHelpers`.

Common patterns are:

- `lambda.Compile()` for ordinary CLR delegate compilation;
- `lambda.Compile(emitDebugSymbols)` through DLR helpers when debug-symbol support matters;
- `lambda.LightCompile()` when the caller wants an interpreted-first delegate backed by `LightCompiler`.

In this mode, execution is still initiated through `ScriptCode.Run(Scope)`, but the actual body may simply invoke a compiled delegate that closes over the current scope and language context.

## IL Emission And Save-To-Assembly Path

For scenarios that need explicit code generation or persisted code artifacts, the DLR also provides emit-oriented infrastructure.

Important pieces include:

- `AssemblyGen`
- `TypeGen`
- `ILGen`
- `DynamicILGen`
- `SavableScriptCode` when save-to-assembly scenarios are supported

This path is less about basic host execution and more about generating or saving CLR code.

It is still part of the same overall pipeline because the language compiler can choose an emitted representation instead of an interpreted one.

## Errors And Diagnostics Through The Pipeline

Diagnostics move through the same path as compilation and execution.

Key pieces are:

- `ErrorSink` for compilation-time reporting;
- `SyntaxErrorException` for parse or compile failures;
- `SourceSpan` and `SourceLocation` for source mapping;
- `DebugInfo` and interpreted-frame trace support for the light interpreter.

This is why `SourceUnit` stays attached to `ScriptCode`: source metadata is needed well beyond initial parsing.

## What The DLR Guarantees Versus What The Language Owns

The most useful architectural distinction is this:

The DLR guarantees:

- source and hosting abstractions;
- scope and runtime abstractions;
- the `LanguageContext` contract;
- reusable `ScriptCode` and `CompiledCode` abstractions;
- shared interpreter, delegate, and code-generation infrastructure.

The language owns:

- grammar and parser;
- semantic analysis and binding rules;
- lowering strategy;
- the concrete `ScriptCode` implementation;
- the choice of execution backend.

## Practical Reading Order In The Codebase

For contributors trying to trace a real execution path, a useful reading order is:

1. `Microsoft.Scripting.Hosting.ScriptEngine`
2. `Microsoft.Scripting.Hosting.ScriptSource`
3. `Microsoft.Scripting.SourceUnit`
4. `Microsoft.Scripting.Runtime.LanguageContext`
5. `Microsoft.Scripting.ScriptCode`
6. language-specific `CompileSourceCode` implementation outside the DLR base layer
7. `Microsoft.Dynamic.Interpreter.LightCompiler`
8. `Microsoft.Dynamic.Interpreter.LightDelegateCreator`
9. `Microsoft.Dynamic.Interpreter.LightLambda`
10. `Microsoft.Dynamic.Interpreter.Interpreter`

That sequence moves from host API to runtime contract to one of the main shared execution backends.

## Conclusion

The DLR execution pipeline is intentionally split into two halves:

- a shared hosting/runtime framework that carries source text, options, scopes, diagnostics, and execution contracts;
- a language-defined compilation stage that can then reuse shared DLR execution machinery such as the light interpreter or delegate and IL generation helpers.

That split is what lets multiple dynamic languages share the same runtime substrate without forcing them into a single parser or compiler implementation.