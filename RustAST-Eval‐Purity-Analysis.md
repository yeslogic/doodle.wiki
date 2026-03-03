# Short-Circuit Analysis and EvalPurity

This document serves as a high-level explanation of `doodle::codegen::rust_ast::short_circuit`, including
the traits `ShortCircuit`, `ShortCircuitExt`, `ValueCheckpoint`, and the enum `EvalPurity`. Though the details
of the implementation of these may change, the overall design requirement that they were engineered to solve,
and the manner in which they address this requirement, should be relatively invariant.

## Background

If we start with a `FormatModule` of the following (simplified) contents:

```
FormatModule { formats: [F1, ..., FN] }
```

and run it through the code-generation pipeline, we will end up with an output stream of Rust source-code consisting of:

- Definitions for any ad-hoc types (`struct` for Record and `enum` for Variant-Union) constructively implied by the formats
- `N` standalone function definitions `Decoder_[..]` corresponding to each of the registered formats `F1` through `FN`

To reframe this, we specifically *do not* generate standalone functions for any unregistered sub-formats within `F1` through `FN`, and instead the relevant decoder logic is embedded in the body of the decoder for the registered `Fi` in which they are included. We refer to such blocks generally as 'embedded decoder logic', which we further abbreviate to EDL.

Due to the nature of control-flow in Rust, however, certain natural items in the generated AST for the 'decoding logic' of a format can behave differently when embedded in a super-format decoder or when the format being decoded is top-level.

For example, consider the following naive approach to embedding:

```rust
pub fn Decode_top_level(input: &mut Parser) -> Result<TopLevel, ParseError> {
    // inlined logic for what might become `Decode_len_vec` if we could promote it ourselves
    let embedded = 'inner: {
        let len: u8 = input.read_byte()?;
        if len == 0 {
            return LenVec::Empty;
        }
        let mut accum = Vec::new();
        for i in 0..len {
            let elem = input.read_byte()?;
            accum.push(elem);
        }
        Ok(LenVec::NonEmpty { len, items: accum })
    };
    Ok(TopLevel { embedded })
}
```

Though this particular example is simplified, as the `return` keyword is largely eschewed in generated code except where short-circuiting is necessary (e.g. `UnionNondet` decoding) or returning `Err(..)` values (which would get propagated up the call-stack anyway via `?`), we can clearly see that the embedded decoding logic unwittingly attempts to return `LenVec::Empty` to the caller of `Decode_top_level` rather than to what it assumes to be its caller but is in fact its superior AST context, the overall body of `Decode_top_level`.

To avoid such issues, we need some static heuristic on EDL blocks that can determine whether or not they exhibit any behavior that would only work as intended if the block in question was in an isolated function context, which can be achieved with simple lambda-abstraction:

```rust
$block => (|| $block)()?  
```

To this end, we have several tools at hand to not only determine which blocks require lambda-abstraction, but to properly transform the blocks accordingly so that they function properly in the revised syntactical context that this induces.

## Short-Circuit

To begin with, we introduce the notion (and terminological convention) of 'short-circuiting' to refer to any line-local behavior that causes, or can potentially cause the following lines within the same function-scope to be skipped.

For example:

```rust
fn f() -> Foo {
    let ret = 'embedded: {
        let mut tmp = Vec::new();
        for i in 0..5 {
            tmp.push(i);
        }
        return('embedded) tmp;   
    };
    Foo(ret)
}
```

Here, we use the (technically invalid) syntax `return('embedded)` to indicate that the *intended* action of the return-statement is to return `tmp` to the 'pseudo-caller', namely that it should skip over any subsequent lines (if any) within `'embedded` and have the overall block `'embedded` evaluate to `tmp`, as if the line used the implicit return syntax

```
        tmp
```

Of course, the actual Rust semantics of `return` do not allow for this, and the actual interpretation is that `f` should return the value `tmp` and skip both the assignment of `ret` and the construction `Foo(ret)`. Not only are these semantics unintended, but the compiler will usually flag such cases as type errors, as `tmp` is of type `Vec::<integer>` and not `Foo`, which presumably expects to hold a value of some definite `Vec<u?>`, and which would work if `return('embedded)` were valid syntax.

In this sense, any `return <X>` statement, and any AST-item that contains such a statement, are short-circuiting, and if they appear in any embedded decoding logic, have to be lambda-abstracted.

Beyond this, we also have the Try-operator `?` to consider. In many cases, these are not automatically short-circuiting to the same degree as keyword-`return`, as long as the EDL in which it appears would naturally be wrapped in a `Try` expression if it were extracted into a standalone function. 

For example:

```rust
fn Decode_foo(p: &mut Parser<'_>) -> Result<Foo, SomeError> {
    let inner = {
        let mut accum = Vec::new();
        for i in 0..5 {
            let elem = Decode_bar(p)?; // -> Result<Bar, SomeError>
            accum.push(elem);
        }
        accum
    }
    Ok(Foo(inner))
}
```

Even if we were to extract a `Decode_bar_vec` function, we would end up with:

```rust
fn Decode_foo(p: &mut Parser<'_>) -> Result<Foo, SomeError> {
    let inner = Decode_bar_vec(p)?; // // -> Result<Vec<Bar>, SomeError>
    Ok(Foo(inner))
}
```

and so the `Ok` branch is unchanged and the error propagates to the caller in the same fashion as to the pseudo-caller.

However, if the value of the overall `Result`-typed EDL is captured in a binding without a `Try` operator, the `?` within the EDL block **does** cause unintended short-circuiting, and would necessitate lambda-abstraction.