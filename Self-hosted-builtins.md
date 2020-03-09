In Waffle we try to self-host builtins rather than writing them in native Rust code. Why? Because JIT compiler may do lots of optimizations on Waffle bytecode. 

Main principle when implementing some self-hosted builtin is not to use any of other *not self-hosted* functions.