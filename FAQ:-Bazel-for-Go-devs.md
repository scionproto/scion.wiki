A collection of stuff on how to write Go code in the Bazel build env.

### How do I initialize a new Go package for Bazel?

You need to have the `gazelle` CLI tool installed:

```
go get -u github.com/bazelbuild/bazel-gazelle/cmd/gazelle
```

Then run:

```
make gazelle
```

### How do I add a new external dependency to the `WORKSPACE`
```
gazelle update-repos github.com/your/repo
```
or via bazel:
```
bazel run //:gazelle -- update-repos github.com/your/repo
```
[gazelle update-repos (doc)](https://github.com/bazelbuild/bazel-gazelle#update-repos)

### How do I fix undefined symbol errors?

Undefined symbols might be caused by missing auto-generated files. By default, auto-generated files go into `bazel-genfiles`; symbolic links need to created on the GOPATH for all the files in there. To do this, from the root of the project run:

```
make goenv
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

### How do I add a mock?

Add the package name and type you want to mock to `tools/gomocks`, and then run the script. Mock generation is not yet managed by Bazel, so you need to have `mockgen` installed locally (`go get github.com/golang/mock/gomock; go install github.com/golang/mock/mockgen`).