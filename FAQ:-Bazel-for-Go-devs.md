A collection of stuff on how to write Go code in the Bazel build env.

### How do I initialize a new Go package for Bazel?

You need to have the `gazelle` CLI tool installed:

```
mkdir -p ~/go/src/github.com/bazelbuild/
cd ~/go/src/github.com/bazelbuild/
git clone https://github.com/bazelbuild/bazel-gazelle
cd bazel-gazelle
git checkout 0.17.0
go install ./cmd/gazelle
```
(adjust for your `$GOPATH`, and the version of gazelle in [/WORKSPACE](/scionproto/scion/tree/master/WORKSPACE)).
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

Make sure that the version of `mockgen` you've installed matches the version of `gomock` as specified in the `WORKSPACE` file.

To re-generate all mocks run:

`make mocks`

You can also only generate certain packages by setting a env var:

`PKG_MATCHER=svc make mocks`

This generates only packages that contain `svc` in the import path.

### Error `BUILD file not found on package path and referenced by '//:fetch'` during base image build

Assume you have a dependency in the `WORKSPACE` like this:
```py
go_repository(
    name = "com_github_buildkite_go_buildkite",
    commit = "568b6651b687ccf6893ada08086ce58b072538b6",
    importpath = "github.com/buildkite/go-buildkite",
)
```
And you use this in some library and then when you build the base image (as described in https://github.com/scionproto/scion/wiki/How-to-build-a-new-SCION-base-image-for-CI) you have the following error:
```
ERROR: /home/scion/go/src/github.com/scionproto/scion/BUILD.bazel:9:1: no such package '@com_github_buildkite_go_buildkite//': BUILD file not found on package path and referenced by '//:fetch'
ERROR: Evaluation of query "deps(//:fetch)" failed: errors were encountered while computing transitive closure
The command '/bin/sh -c set -ex ;     tools/fetch.sh > BUILD.bazel ;     bazel fetch --noshow_progress //:fetch 2>&1 ;     rm -rf /home/scion/.cache/bazel/_bazel_scion/*/external/*/\.git ;     sudo tar czf /scioncache/bazel.tar.gz --owner=scion -C ~ .cache/bazel;     sudo rm -r ~/.cache/bazel;     sudo rm -r ./*' returned a non-zero code: 2
```
This is because the main directory of the repository doesn't contain any go file, so gazelle will only generate `BUILD.bazel` files in sub-directories. You can instruct the fetcher tool to explicitly look into a sub-directory by indicating it with a case in the fetcher tool (`tools/fetch.sh`):
```bash
extra_import() {
    case "$1" in
         ...
        com_github_buildkite_go_buildkite)
            echo "buildkite" ;;
          ...
    esac
}
```