# A self-hosted GitHub Actions runner: GitHub's actions-runner, with current
# Ubuntu packages and the tools that ubuntu-latest ships and actions-runner
# lacks. The Actions Runner workflow builds it each day; see readme.md.
#
# A workflow keeps its own install step behind a guard, such as
# `command -v gcc`, so it still runs on a stock runner.
ARG BASE=ghcr.io/actions/actions-runner:latest
FROM ${BASE}
USER root
# eatmydata turns off dpkg's sync of each package, which is slow on slow disks.
RUN apt-get update -qq \
 && apt-get install -y -qq --no-install-recommends eatmydata \
 && DEBIAN_FRONTEND=noninteractive eatmydata apt-get upgrade -y -qq \
 && DEBIAN_FRONTEND=noninteractive eatmydata apt-get install -y -qq \
      gcc libc6-dev make openssl gzip xz-utils postgresql \
 && rm -rf /var/lib/apt/lists/*

# Go and Node.js in the layout of the runner's tool cache, which each job starts
# with empty. A job links them into $RUNNER_TOOL_CACHE before setup-go and
# setup-node, which then download nothing when the version is one of these.
# ./tools writes tools.txt: a tool, its version, URL and sha256 on each line.
COPY tools.txt /opt/toolcache-src/tools.txt
RUN set -eu; cd /tmp; \
    while read -r tool version url sha256; do \
      dir="/opt/toolcache/${tool}/${version}"; \
      curl -fsSL --retry 3 -o tool.tar "${url}"; \
      echo "${sha256}  tool.tar" | sha256sum -c -; \
      mkdir -p "${dir}/x64"; \
      tar -xf tool.tar -C "${dir}/x64" --strip-components=1 --no-same-owner; \
      touch "${dir}/x64.complete"; \
      rm tool.tar; \
    done < /opt/toolcache-src/tools.txt; \
    rm -r /opt/toolcache-src; \
    chown -R runner /opt/toolcache
USER runner
