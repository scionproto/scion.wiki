A collection of stuff on how to write Go code in the Bazel build env.

### How do I initialize a new Go package for Bazel?

You need to have the `gazelle` CLI tool installed:

```
go get -u github.com/bazelbuild/bazel-gazelle/cmd/gazelle
```

Then run:

```
gazelle update go/lib/your/package/path
```