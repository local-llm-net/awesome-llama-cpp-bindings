# Awesome llama.cpp Bindings

A curated list of open source bindings, wrappers and plugins that let you use [llama.cpp](https://github.com/ggml-org/llama.cpp) from languages and engines other than C and C++.

llama.cpp is a C/C++ library and set of tools for running large language models on your own hardware, using model files in the GGUF format. Most applications are not written in C++, so people build "bindings": packages that load the llama.cpp library and expose it in another language, such as Python, JavaScript, Go, C#, Swift or Dart, or inside a game engine such as Unity or Godot. A binding lets a program load a model and generate text in the same process, without running a separate server. This list collects those bindings by language, so that you can find a maintained one for your stack and see which projects are behind it. It also lists a few native runtimes that read GGUF files without using llama.cpp, for cases where a native dependency is a problem.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [C# and .NET](#c-and-net)
- [Clojure](#clojure)
- [Dart and Flutter](#dart-and-flutter)
- [Go](#go)
- [Java](#java)
- [JavaScript and TypeScript](#javascript-and-typescript)
- [Julia](#julia)
- [Kotlin](#kotlin)
- [Python](#python)
- [Ruby](#ruby)
- [Rust](#rust)
- [Swift](#swift)
- [Game engines](#game-engines)
- [Several languages](#several-languages)
- [GGUF runtimes without llama.cpp](#gguf-runtimes-without-llamacpp)
- [Upstream and related projects](#upstream-and-related-projects)
- [Related lists](#related-lists)

## C# and .NET

- [LLamaSharp](https://github.com/SciSharp/LLamaSharp) - C# and .NET library that wraps llama.cpp to run LLaMA, LLaVA and other GGUF models locally.

## Clojure

- [llama.clj](https://github.com/phronmophobic/llama.clj) - Clojure wrapper for llama.cpp for running models locally from the JVM.

## Dart and Flutter

- [fllama](https://github.com/Telosnex/fllama_cpp) - Flutter plugin that runs llama.cpp on mobile, desktop and the web.
- [llama_cpp_dart](https://github.com/netdur/llama_cpp_dart) - Dart bindings for llama.cpp, with low-level FFI access and higher-level helpers for Dart and Flutter apps.
- [llamafu](https://github.com/local-llm-net/llamafu) - Flutter plugin for on-device inference on iOS and Android through llama.cpp FFI (maintained by the list authors).

## Go

- [yzma](https://github.com/hybridgroup/yzma) - Go package that calls llama.cpp through purego, without cgo, for local inference on Linux, macOS, Windows and WebAssembly.

## Java

- [java-llama.cpp](https://github.com/kherud/java-llama.cpp) - Java bindings for llama.cpp through JNI, published to Maven Central.

## JavaScript and TypeScript

- [llama.rn](https://github.com/mybigday/llama.rn) - React Native binding of llama.cpp for running models on iOS and Android.
- [node-llama-cpp](https://github.com/withcatai/node-llama-cpp) - Node.js bindings for llama.cpp with TypeScript types, prebuilt binaries and JSON-schema-constrained generation.
- [wllama](https://github.com/ngxson/wllama) - WebAssembly build and TypeScript bindings of llama.cpp for inference inside the browser.

## Julia

- [LlamaCpp.jl](https://github.com/marcom/LlamaCpp.jl) - Julia interface to llama.cpp.

## Kotlin

- [Llamatik](https://github.com/llamatik/Llamatik) - Kotlin Multiplatform SDK that runs llama.cpp on Android, iOS, desktop JVM and WebAssembly.

## Python

- [llama-cpp-python](https://github.com/abetlen/llama-cpp-python) - Python bindings for llama.cpp with a high-level API and an optional OpenAI-compatible web server.
- [xllamacpp](https://github.com/xorbitsai/xllamacpp) - Python bindings for llama.cpp with an embedded OpenAI-compatible server and continuous batching.

## Ruby

- [llama_cpp.rb](https://github.com/yoshoku/llama_cpp.rb) - Ruby bindings for llama.cpp, distributed as a gem.

## Rust

- [llama-cpp-rs](https://github.com/dialai-ca/llama-cpp-rs) - Rust bindings for llama.cpp, published as the `llama-cpp-2` and `llama-cpp-sys-2` crates.

## Swift

- [llama-cpp-swift](https://github.com/srgtuszy/llama-cpp-swift) - Swift package with bindings for the llama.cpp library.
- [LLM.swift](https://github.com/eastriverlee/LLM.swift) - Swift library built on llama.cpp for running models locally on macOS, iOS, watchOS, tvOS and visionOS.

## Game engines

- [Llama-Unreal](https://github.com/getnamo/Llama-Unreal) - Unreal Engine 5 plugin that embeds llama.cpp.
- [LLMUnity](https://github.com/undreamai/LLMUnity) - Unity package for adding local LLM characters and retrieval to games, built on llama.cpp.
- [NobodyWho](https://github.com/nobodywho-ooo/nobodywho) - Local inference engine built on llama.cpp with a Godot plugin and packages for Flutter and Python.

## Several languages

- [mullama](https://github.com/local-llm-net/mullama) - Local LLM runtime built on llama.cpp with native bindings for Rust, Python, Node.js, Go, PHP and C, and an Ollama-style CLI and server (maintained by the list authors).

## GGUF runtimes without llama.cpp

These projects read GGUF model files with their own inference code instead of binding to llama.cpp.

- [Candle](https://github.com/huggingface/candle) - Minimalist machine learning framework for Rust from Hugging Face, which can load quantized GGUF models.
- [llama3.java](https://github.com/mukel/llama3.java) - Llama 3 inference in a single file of pure Java that reads GGUF models.
- [llmdot](https://github.com/local-llm-net/llmdot) - Managed .NET runtime for local GGUF models, distributed as a NuGet package with optional GPU backends (maintained by the list authors).
- [mistral.rs](https://github.com/EricLBuehler/mistral.rs) - Rust inference engine that supports GGUF models alongside other formats.
- [unillm](https://github.com/local-llm-net/unillm) - Modular Rust inference runtime that loads GGUF and SafeTensors weights behind one model trait (maintained by the list authors).

## Upstream and related projects

- [ggml](https://github.com/ggml-org/ggml) - Tensor library that llama.cpp is built on.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - The C/C++ library and tools that the bindings in this list wrap.
- [llamafile](https://github.com/mozilla-ai/llamafile) - Packages llama.cpp and a model into a single executable file that runs on several operating systems.

## Related lists

- [Awesome Local LLM](https://github.com/rafska/awesome-local-llm) - Platforms, tools and resources for running LLMs locally.
- [Awesome Local LLM Servers](https://github.com/local-llm-net/awesome-local-llm-servers) - Local servers with OpenAI-, Anthropic- and Ollama-compatible APIs (maintained by the list authors).
- [Awesome Mobile LLM](https://github.com/stevelaskaridis/awesome-mobile-llm) - Papers, frameworks and resources for running LLMs on mobile and edge devices.
- [Awesome Rust LLM Inference](https://github.com/local-llm-net/awesome-rust-llm-inference) - Rust crates and tools for running and serving LLMs (maintained by the list authors).

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by local-llm-net, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
