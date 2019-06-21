# Overview
We currently run two pipelines on Buildkite:
- Master pushes trigger a full pipeline that runs integration tests with a dockerized topology and triggers acceptance tests
- PR pushes trigger a reduced pipeline, to run the full pipeline on a PR create a new build using the Buildkite user interface with `refs/pull/<PR number>/head` as branch for a PR. 

## Starting Acceptance tests from PR
Our builds have a step called: *Print curl command to trigger acceptance tests* this step prints instructions on how to trigger the acceptance test pipeline through curl with accesstoken or manually.

## Select subset of acceptance tests
You can specify the acceptance tests you'd like to run. E.g. set `ACCEPTANCE_TEST="br"` as a regexp-style environment variable on the user interface or curl command.