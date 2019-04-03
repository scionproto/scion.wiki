A collection of stuff on how to write Go code in the Bazel build env.

### How do I initialize a new Go package for Bazel?

You need to have the `gazelle` CLI tool installed:

```
go get -u github.com/bazelbuild/bazel-gazelle/cmd/gazelle
```

Then run:
Since https://github.com/scionproto/scion/commit/9a8e66faff8f05a45a26dcec47391875b55d009b
```
make gazelle
```

Before:
```
gazelle update -index=false -external=external go/lib/your/package/path
```
(`-index=false -external=external` is to make sure that gazelle uses the `@..` importing and not `//vendor`)

### How do I add a new external dependency to the `WORKSPACE`
```
gazelle update-repos github.com/your/repo
````
[gazelle update-repos (doc)](https://github.com/bazelbuild/bazel-gazelle#update-repos)

### How do I fix undefined symbol errors?

Undefined symbols might be caused by missing auto-generated files. By default, auto-generated files go into `bazel-genfiles`; symbolic links need to created on the GOPATH for all the files in there. To do this, from the root of the project run:

```
for src in bazel-genfiles/go/proto/*; do ln -s ../../$src go/proto/`basename $src`; done
```

### How do I fix my editor not finding symbols?

See previous question.

### How do I investigate a test that is failing only when run with Bazel?

To stress test a flaky test:
```
bazel test --runs_per_test=100 //go/your/package/name:go_default_test
```

To enable detailed  Goconvey output in Bazel tests:
```
bazel test --runs_per_test=100 //go/your/package/name:go_default_test --test_arg=-convey-story
```

### Why does x depend on y?

```
bazel query "somepath(//foo:foo, third_party/zlib:zlibonly)"
```

### Mocked symbols are not found when using go tools. How do I fix this?

Go tools require that mock files be on the Go path. To fix this create symlinks by running:

```
tools/linkfarm.sh create
```

Please read the caveats in the file before using it.