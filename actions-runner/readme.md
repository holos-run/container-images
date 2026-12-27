# actions-runner

`ghcr.io/holos-run/actions-runner` is GitHub's
[actions-runner](https://github.com/actions/runner) image for self-hosted
runners, with the tools that `ubuntu-latest` ships and it lacks:
build-essential (gcc, g++, libc6-dev, make and dpkg-dev), openssl, PostgreSQL,
eatmydata, Go and Node.js. It is for linux/amd64 only.

The [Actions Runner](../.github/workflows/actions-runner.yaml) workflow builds
it each day, so it holds the security updates of:

- the newest release of actions/runner,
- the Ubuntu packages, the base image's too,
- each Go line that Go supports, and Node.js 22 and 24.

It checks the image before it pushes, and pushes only when the contents
changed. `latest` is the newest image. Each push also gets a tag of its own,
such as `2.339.1-20261223.4`: the runner release, the day and the run.

## Go and Node.js

They are in `/opt/toolcache`, in the layout of the runner's tool cache. A job
links them before `setup-go` and `setup-node`, which then download nothing for
a version that the image holds:

```bash
if [ -d /opt/toolcache ]; then
  mkdir -p "${RUNNER_TOOL_CACHE}" && ln -sfn /opt/toolcache/* "${RUNNER_TOOL_CACHE}/"
fi
```

`KEEP_GO` in [`tools`](tools) names older Go releases that a `go.mod` still
asks for. `NODE_LINES` names the Node.js lines.

## Build it locally

```bash
./tools > tools.txt
docker build -t actions-runner .
./check actions-runner
```
