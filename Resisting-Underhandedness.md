## Code Health

* [clippy] is a tool that adds many lints to the Rust compiler to catch common mistakes. See this [post] to understand how it can help.

[clippy]: https://github.com/Manishearth/rust-clippy
[post]: [http://manishearth.github.io/blog/2017/01/21/mitigating-underhandedness-clippy/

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

## Testing

* [quickcheck] is a library to generate random input for test cases.

[quickcheck]: https://github.com/BurntSushi/quickcheck

# Coding with Unsafe Code

* [Rustonomicon] is a book all about how to write safe unsafe code.
* [Too Many Lists] is a book all about writing a doubly linked list, which needs `unsafe` to resolve the ambiguity on who is responsible for destroying the link list nodes.

[Rustonomicon]: https://doc.rust-lang.org/nomicon/
[Too Many Lists]: http://cglab.ca/~abeinges/blah/too-many-lists/book/