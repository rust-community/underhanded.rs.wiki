This is a living document all about unsafety and general underhandedness. Please help keep this article up to date with any and all relevant articles and links.

## Articles and Blogs about Safely using Unsafety

* [Rust Book] chapter on unsafe.
* [Rustonomicon] is a book all about how to write safe unsafe code.
* [Too Many Lists] is a book all about writing a doubly linked list, which needs `unsafe` to resolve the ambiguity on who is responsible for destroying the link list nodes.
* [John Regehr] is a professor at the University of Utah, and has focused his research on automatically discovering software bugs. He also spoke about compiler fuzzing at the [Bay Area Rust Meetup][regehr-meetup] in 2014.
* [RFC forming the Memory Model Strike Team]. This Rust Compiler subteam formed to explore, document, and improve how to safely use `unsafe` in Rust. Discussions from the team can be found [here][irlo-unsafe].
* [If You Use Unsafe, You Should Be Using Compiletest][erickt-compiletest] - an article about using [compiletest] to test assumptions about unsafe code.
* [Reflections on Rusting Trust] - an article exploring the implications attacks being hidden inside the Rust compiler, and how the community could prevent such attacks.

[Rust Book]: https://doc.rust-lang.org/book/unsafe.html
[Rustonomicon]: https://doc.rust-lang.org/nomicon/
[Too Many Lists]: http://cglab.ca/~abeinges/blah/too-many-lists/book/
[John Regehr]: http://blog.regehr.org/archives/category/software-correctness
[regehr-meetup]: https://air.mozilla.org/rust-meetup-may-2014/
[RFC forming the Memory Model Strike Team]: https://github.com/rust-lang/rfcs/blob/master/text/1643-memory-model-strike-team.md
[irlo-unsafe]: https://internals.rust-lang.org/c/language-design/unsafe-code-guidelines
[erickt-compiletest]: http://erickt.github.io/blog/2015/09/22/if-you-use-unsafe/
[compiletest]: https://github.com/laumann/compiletest-rs
[Reflections on Rusting Trust]: http://manishearth.github.io/blog/2016/12/02/reflections-on-rusting-trust/

## Testing

* [Rust Book][testing-book] chapter on testing.
* [quickcheck] is a library to generate random input for test cases.
* [compiletest] is a test framework that allows developers to check if their code is properly failing to compile. This helps to validate if you are creating a safe wrapper around unsafe code.

[testing-book]: https://doc.rust-lang.org/book/testing.html
[quickcheck]: https://github.com/BurntSushi/quickcheck
[compiletest]: https://github.com/laumann/compiletest-rs

## Fuzzing

* [afl.rs] is a [Fuzz Testing][fuzz_testing] tool that generates pseudo-random data as input into a binary. It is built upon the tool [American fuzzy lop][afl]. See this [post][afl_post] to see how to get it up and running.
* [cargo-fuzz] is a new fuzzing tool that is built upon the LLVM project [libfuzzer]. As opposed to [afl.rs], [libfuzzer] links directly to the thing-to-be-tested, and directly fuzzes a function.
 * [Using cargo-fuzz to find bugs in capnproto-rust](https://dwrensha.github.io/capnproto-rust/2017/02/27/cargo-fuzz.html)
* [rust-san] has a series of examples on how to use Rust's new experimental support for [AddressSanitizer], [LeakSanitizer], [MemorySanitizer], and [ThreadSanitizer].

[afl.rs]: https://github.com/rust-fuzz/afl.rs
[fuzz_testing]: https://en.wikipedia.org/wiki/Fuzz_testing]
[afl]: http://lcamtuf.coredump.cx/afl/
[afl_post]: http://blog.troutwine.us/2017/01/06/american-fuzzy-loping-rust/
[cargo-fuzz]: https://github.com/rust-fuzz/cargo-fuzz
[libfuzzer]: http://llvm.org/docs/LibFuzzer.html
[rust-san]: https://github.com/japaric/rust-san
[AddressSanitizer]: https://clang.llvm.org/docs/AddressSanitizer.html
[LeakSanitizer]: https://clang.llvm.org/docs/LeakSanitizer.html
[MemorySanitizer]: https://clang.llvm.org/docs/MemorySanitizer.html
[ThreadSanitizer]: https://clang.llvm.org/docs/ThreadSanitizer.html

## Code Health

* [clippy] is a tool that adds many lints to the Rust compiler to catch common mistakes. See this [post][clippy-post] to understand how it can help.
* [rustfmt] is a tool to automatically and consistently format Rust code. It can be used to help avoid underhanded syntax formatting.

[clippy]: https://github.com/Manishearth/rust-clippy
[clippy-post]: http://manishearth.github.io/blog/2017/01/21/mitigating-underhandedness-clippy/
[rustfmt]: https://github.com/rust-lang-nursery/rustfmt

## Security

* [RustSec Advisory Database] is a repository of security advisories filed against Rust crates.
* [cargo-audit] is tool that will audit a `Cargo.lock` file for the use of crates with security vulnerabilities.

[RustSec Advisory Database]: https://github.com/RustSec/advisory-db
[cargo-audit]: https://github.com/RustSec/cargo-audit

## Rust Bugs

* [I-unsound] - open soundness issues in the Rust compiler that are a likely target for avoiding the Rust
* [Rust version 1.15.1] was released due to a bug in 1.15.0 where `as_mut_slice` was accidentally written to apply to immutable functions:

```rust
pub fn as_mut_slice(&self) -> &mut [T] {
    unsafe {
        slice::from_raw_parts_mut(self.ptr as *mut T, self.len())
    }
}
```

[I-unsound]: https://github.com/rust-lang/rust/issues?q=is%3Aopen+is%3Aissue+label%3AI-unsound
[Rust version 1.15.1]: https://blog.rust-lang.org/2017/02/09/Rust-1.15.1.html
[discovered]: https://www.reddit.com/r/rust/comments/5roiq7/announcing_rust_115/dd8vujs/