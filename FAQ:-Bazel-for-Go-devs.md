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

### How do I fix undefined symbol errors?

Undefined symbols might be caused by missing auto-generated files. By default, auto-generated files go into `bazel-genfiles`; symbolic links need to created on the GOPATH for all the files in there. To do this, from the root of the project run:

```
for src in bazel-genfiles/go/proto/*; do ln -s ../../$src go/proto/`basename $src`; done
```

### How do I fix my editor not finding symbols?

See previous question.