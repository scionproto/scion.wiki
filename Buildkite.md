We currently run two pipelines on Buildkite, one for PRs and one on master.
The difference is that we additionally run integration tests with a dockerized topology and acceptance tests on master. If you want to trigger this pipeline on your PR, create a new build using the Buildkite interface, use `refs/pull/<PR number>/head` as branch for a PR.

You can specify the acceptance tests you'd like to run. E.g. set `ACCEPTANCE_TEST="br"` as a regexp-style environment variable on the interface.