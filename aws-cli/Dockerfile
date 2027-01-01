FROM public.ecr.aws/amazonlinux/amazonlinux:2023.12.20261219.0-minimal@sha256:115cd96018a95d1e173735e9f947986b0fe2bd6015e4e3f6e9dea9130f303c65

HEALTHCHECK NONE

ENTRYPOINT []

ARG USER_NAME=default
ARG USER_HOME=/home/default
ARG USER_ID=1000

SHELL ["/bin/bash", "-euo", "pipefail", "-c"]

# FIXME @TL golang needed until Amazon Linux gets an yq package
RUN dnf upgrade -y \
    && dnf install -y \
    amazon-ssm-agent-3.3.5828.0-1.amzn2023 \
    awscli-2-2.38.0-1.amzn2023.0.2 \
    bash-5.2.15-1.amzn2023.0.2 \
    bzip2-1.0.8-6.amzn2023.0.2 \
    curl-minimal-8.21.0-5.amzn2023.0.5 \
    diffutils-3.8-1.amzn2023.0.2 \
    findutils-1:4.8.0-2.amzn2023.0.2 \
    git-2.50.1-1.amzn2023.0.2 \
    golang-1.26.12-1.amzn2023.0.1 \
    grep-3.8-1.amzn2023.0.4 \
    gzip-1.12-1.amzn2023.0.1 \
    iputils-20210202-2.amzn2023.0.4 \
    jq-1.8.1-60.amzn2023 \
    libxml2-2.10.4-1.amzn2023.0.22 \
    make-1:4.3-5.amzn2023.0.2 \
    openssh-9.9p1-16.amzn2023.0.1 \
    patch-2.7.6-14.amzn2023.0.2 \
    pcre2-tools-10.40-1.amzn2023.0.5 \
    pwgen-2.08-11.amzn2023 \
    python3-3.9.25-1.amzn2023.0.12 \
    python3-pip-21.3.1-2.amzn2023.0.22 \
    python3.11-3.11.18-1.amzn2023.0.2 \
    python3.11-pip-22.3.1-2.amzn2023.0.15 \
    python3.12-3.12.16-2.amzn2023.0.2 \
    python3.12-pip-23.2.1-4.amzn2023.0.12 \
    python3.13-3.13.18-1.amzn2023.0.2 \
    python3.13-pip-24.2-259.amzn2023.0.9 \
    python3.14-3.14.11-1.amzn2023.0.1 \
    python3.14-pip-26.1.1-1.amzn2023.0.4 \
    rsync-3.5.2-1.amzn2023.0.1 \
    sed-4.8-7.amzn2023.0.2 \
    tar-2:1.34-1.amzn2023.0.4 \
    unzip-6.0-68.amzn2023.0.2 \
    wget-1.21.3-1.amzn2023.0.5 \
    xz-5.2.5-9.amzn2023.0.2 \
    zip-3.0-28.amzn2023.0.4 \
    && dnf clean all \
    && rm -rf /var/cache/yum

COPY pipx /tmp/pipx

# Each pipx/*/requirements.txt is a pip-compile lock, with hashes, of the
# requirements.in next to it. Install pipx itself (FIXME @TL workaround until
# Amazon Linux gets a pipx package), then the pip of pipx's shared venv, then
# each app in its own venv. --require-hashes fails the build if a package is
# missing from the lock. The shared venv is created first because pipx passes
# --pip-args to its creation too, and pip is only in the _shared lock.
RUN pip3.14 install --no-cache-dir --break-system-packages --require-hashes --requirement /tmp/pipx/_bootstrap/requirements.txt \
    && pipx ensurepath --global \
    && pipx upgrade-shared --global --pip-args="--no-cache-dir --require-hashes --constraint=/tmp/pipx/_shared/requirements.txt" \
    && for app in /tmp/pipx/[!_]*/; do \
        pipx install --python python3.14 --global --pip-args="--no-cache-dir --require-hashes --constraint=${app}requirements.txt" "$(sed -e 's/#.*//' -e '/^[[:space:]]*$/d' "${app}requirements.in")" || exit 1; \
    done \
    && rm -rf /tmp/pipx

COPY go.mod /tmp/go.mod

# FIXME @TL workaround until Amazon Linux gets an yq package
# hadolint ignore=DL3062 # [Pin versions]: versions are pinned
RUN grep -E '^require\s+[a-zA-Z0-9/._-]+\s+v[0-9]+\.[0-9]+\.[0-9]+$' /tmp/go.mod | awk '{print $2"@"$3}' | while read -r package; do \
        GOBIN=/usr/local/bin go install "${package}"; \
    done \
    && rm -f /tmp/go.mod

RUN chmod 777 /opt \
    && adduser --home-dir "${USER_HOME}" --uid "${USER_ID}" "${USER_NAME}"

USER "${USER_NAME}"

ENV HOME="${USER_HOME}"

WORKDIR /opt
