# The box the agent works in. node:22-bookworm already carries git, curl, python3 and
# a compiler toolchain. The base is pinned by digest; Debian security updates below
# require mirror access at build time. Dependabot proposes base bumps weekly.
FROM node:22-bookworm@sha256:7c400d78797d8cbe3f6bb21d2227b86af4cd24b0014cc9f62ff989cc16de988e

# ImageMagick ships in the full image for building native modules that rarely need it.
# A scan found 13 HIGH CVEs in it, and an agent has no business decoding hostile images
# in a box whose point is containment. Refresh OS packages before removing it: even
# the newest Node base can lag Debian security fixes. Runtime stays unprivileged.
USER root
RUN apt-get update \
 && apt-get upgrade -y \
 && apt-get purge -y --auto-remove 'imagemagick*' 'libmagick*' \
 && rm -rf /var/lib/apt/lists/* \
 && git --version && curl --version | head -1 && python3 --version && gcc --version | head -1 && make --version | head -1

# Uid 1000 ("node") is the only user the agent gets. No sudo is installed.
USER node
WORKDIR /work
ENV HOME=/home/node \
    NPM_CONFIG_CACHE=/tmp/.npm \
    NPM_CONFIG_UPDATE_NOTIFIER=false
CMD ["sleep", "infinity"]
