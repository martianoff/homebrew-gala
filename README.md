# Homebrew tap for GALA

[GALA](https://gala.fyi) is a statically typed, functional-first language that transpiles to Go.

```sh
brew install martianoff/gala/gala
gala version
```

GALA compiles programs through the Go toolchain, so the formula depends on `go`.

The formula is generated from each release's checksums by
[`tools/install/render_packaging.sh`](https://github.com/martianoff/gala/blob/master/tools/install/render_packaging.sh)
in the main repository. Report problems in [martianoff/gala](https://github.com/martianoff/gala/issues).
