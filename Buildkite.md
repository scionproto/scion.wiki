# Overview
We currently run two pipelines on Buildkite:
- Master pushes trigger a full pipeline that runs integration tests with a dockerized topology and triggers acceptance tests
- PR pushes trigger a reduced pipeline, to run the full pipeline on a PR create a new build using the Buildkite user interface with `refs/pull/<PR number>/head` as branch for a PR. 

## Starting Acceptance tests from PR
Our builds have a step called: *Print curl command to trigger acceptance tests* this step prints instructions on how to trigger the acceptance test pipeline through curl with accesstoken or manually. Here's an example of what it looks like:
```
# Run the following curl command to execute acceptance tests for this commit. Use a Buildkite token with the "Modify Builds" scope
curl -X POST -H "Authorization: Bearer ${ACCEPTANCE_ACCESS_TOKEN}" "https://api.buildkite.com/v2/organizations/scionproto/pipelines/acceptance/builds" \
  -d '{
    "commit": "536b74525df9814f21fd893477f39e68ae151ad9",
    "branch": "Hermain:buildkite-acceptance-pipeline",
    "message": "Triggered from curl, branch: Hermain:buildkite-acceptance-pipeline, commit: 536b74525df9814f21fd893477f39e68ae151ad9",
    "env": {
      "TAG": "3315"
    }
}'

An alternative is to start a new build in the buildkite ui with branch /refs/pull/${PR_NUMBER}/head and environment TAG=${BUILDNUMBER} where buildnumber is the buildkite buildnumber of a build of scion against which to run the acceptance tests.
```

## Select subset of acceptance tests
You can specify the acceptance tests you'd like to run. E.g. set `ACCEPTANCE_TEST="br"` as a regexp-style environment variable on the user interface or curl command.