# `rust_ast` Heuristics for Lambda Abstraction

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
            return LenVec::Empty; // Incorrect behavior
        }
        let mut accum = Vec::new();
        for i in 0..len {
            let elem = input.read_byte()?;
            accum.push(elem);
        }
        LenVec::NonEmpty { len, items: accum }
    };
    Ok(TopLevel { embedded })
}
```

Though this particular example is simplified, as the `return` keyword is largely eschewed in generated code except where short-circuiting is necessary (e.g. `UnionNondet` decoding) or returning `Err(..)` values (which would get propagated up the call-stack anyway via `?`), we can clearly see that the embedded decoding logic unwittingly attempts to return `LenVec::Empty` to the caller of `Decode_top_level` rather than to what it assumes to be its caller but is in fact its superior AST context, the overall body of `Decode_top_level`.

To avoid such issues, we need some static heuristic on EDL blocks that can determine whether or not they exhibit any behavior that would only work as intended if the block in question was in an isolated function context, which can be achieved with simple lambda-abstraction:

```rust
$block => (|| $block)()?
```

(assuming that `$block` has overall type `Result<_, ParseError>`). 

To this end, we have several tools at hand to not only determine which blocks require lambda-abstraction, but to properly transform the blocks accordingly so that they function properly in the revised syntactical context that this induces.

## Short-Circuiting

To begin with, we introduce the notion (and terminological convention) of 'short-circuiting' to refer to any line-local behavior that causes, or can potentially cause the following lines within the same function-scope to be skipped. (For these purposes, we are ignoring `panic!` and related effects that permeate the call-stack regardless of lambda-abstraction, and which therefore fall outside of the problem-space in question).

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

Here, we use the (technically invalid) syntax `return('embedded)` to indicate that the *intended* effect of the return-statement is to return `tmp` to 'pseudo-caller' of the EDL block we have given the label `'embedded`, the `RustStmt` representing the line `let ret = <..>;`. Though this conceptual variation of `return` would still skip any subsequent lines within the block-scope of `'inner`, it would not have any control-flow effect on the body of our function `f`. In practice, it should behave as if it were written as an implicit return:

```
let ret = 'embedded: {
    /* ... */
    tmp
};
```

Of course, the Rust semantics of `return` do not allow for this, instead we get a compiler error from `f` attempting to return a value of the wrong type, skipping both the assignment to `ret` and the return-value construction `Foo(ret)`. Though the end-result will not invariably cause a compiler error, it will nevertheless be incorrect to return the value from the function rather than resolve the overall block to the appropriate value.

In this sense, any `return <X>;` statement, and any AST-item (block, control statements, etc.) that contains such a statement, are 'short-circuiting', and if they appear in any embedded decoding logic, would have to be lambda-abstracted in order to exhibit the desired behavior (and avoid type-errors).

Beyond this, we also have the Try-operator `?` to consider. In cases without any `return` keywords and which contain `?` operators, whether or not 'short-circuiting' occurs to an extent where lambda-abstraction makes an appreciable difference is largely context-dependent. Simply put, if the lambda-abstraction plus beta-reduction we would employ ends up looking like

```rust
(|| { ... })()?
```

with a trailing `?` operator, the lambda-abstraction is unnecessary; starting with:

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

even if we were to extract a `Decode_bar_vec` function, we would end up with:

```rust
fn Decode_foo(p: &mut Parser<'_>) -> Result<Foo, SomeError> {
    let inner = Decode_bar_vec(p)?; // -> Result<Vec<Bar>, SomeError>
    Ok(Foo(inner))
}
```
leaving the `Ok` case unchanged and propagating the original error back up the call-stack regardless of the lambda-abstraction.

However, if the value of the overall `Result`-typed EDL is captured in a binding without a `Try` operator applied to it, any `?` within the EDL block **will** cause unintended short-circuiting, and would necessitate lambda-abstraction.

```rust
fn Decode_foo(p: &mut Parser<'_>) -> Result<Foo, SomeError> {
    let res = {
        let x = p.parse_byte();
        if x == 0 {
            let ret = Decode_foo_0(p)?;
            Ok(ret)
        } else {
            Err(ParseError::FailToken)
        }
    };
    match res {
        Ok(ret) => return Ok(Foo::Version0(ret)),
        Err(_) => {}
    }
    let res = {
        let x = p.parse_byte();
        if x == 1 {
            let ret = Decode_foo_1(p)?;
            Ok(ret)
        } else {
            Err(ParseError::FailToken)
        }
    };
    match res {
        Ok(ret) => return Ok(Foo::Version1(ret)),
        Err(e) => return Err(e),
    }
}
```

The example above illustrates a code-pattern of the style generated for `Format::UnionNondet`, where we capture a possibly-erroneous result and either early-return a derived value of its contents, or ignore the error and proceed to the next case. In both `let res = { .. }` blocks, the `?` operator is short-circuiting, though ultimately it can be considered non-short-circuiting only for the final such expression, where we return the `Err` directly to the caller in the main body of `Decode_foo` (i.e. outside the EDL blocks). The correct rendering of this code would therefore be:

```rust
fn Decode_foo(p: &mut Parser<'_>) -> Result<Foo, SomeError> {
    let res = (|| {
        let x = p.parse_byte();
        if x == 0 {
            let ret = Decode_foo_0(p)?;
            Ok(ret)
        } else {
            Err(ParseError::FailToken)
        }
    })();
    match res {
        Ok(ret) => return Ok(Foo::Version0(ret)),
        Err(_) => {}
    }
    let res = (|| {
        let x = p.parse_byte();
        if x == 1 {
            let ret = Decode_foo_1(p)?;
            Ok(ret)
        } else {
            Err(ParseError::FailToken)
        }
    })();
    match res {
        Ok(ret) => return Ok(Foo::Version1(ret)),
        Err(e) => return Err(e),
    }
}
```

As such, `Try` expressions are a weaker source of short-circuiting behavior, and EDLs containing can only be short-circuiting if they are not the last expression in the overall function.