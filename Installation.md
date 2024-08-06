LSP-AI is entirely written in Rust. Install it on any platform with [cargo](https://doc.rust-lang.org/cargo/). Be sure to first install rust with [rustup](https://rustup.rs/).

**This is the recommended installation for all users. If you want to use local models we recommend using Ollama. You do not need to install with `llama_cpp`, `metal` or `cublas` to use Ollama.**
```bash
cargo install lsp-ai
```

---

**If you want to use `llama_cpp` (advanced users)**:

Install with the `llama_cpp` feature to use [llama.cpp](https://github.com/ggerganov/llama.cpp). 
```bash
cargo install lsp-ai -F llama_cpp
```

Install with `llama_cpp` and `metal` feature to use [llama.cpp](https://github.com/ggerganov/llama.cpp) models with metal.
```bash
cargo install lsp-ai -F llama_cpp -F metal
```

Install with `llama_cpp` and `cublas` feature to use [llama.cpp](https://github.com/ggerganov/llama.cpp) models with cuBlas.
```bash
cargo install lsp-ai -F llama_cpp -F cuda
```

If you are having compilation errors installing with `cuda` support. You may need to set the `C++` compiler to an older version. You can do so by setting the environment variable: `CXX="g++-11"`.

Note that we use the [llama-cpp-rs](https://github.com/utilityai/llama-cpp-rs) crate to bind to llama.cpp if there are issues compiling Cuda or Metal, please make an issue on their page.