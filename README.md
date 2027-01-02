# AWS CLI

Multi-platform Docker image and GitHub Action to run the AWS CLI and related DevOps tools for CloudFormation and infrastructure as code (`aws-sam-cli`, `checkov`, `cfn-policy-validator`, `jq`, `git`, `zip`, `python`, `perl`...).

Use it as a [GitHub Action](#use-as-a-github-action) or as a [Docker image](https://hub.docker.com/r/leplusorg/aws-cli).

[![Dockerfile](https://img.shields.io/badge/GitHub-Dockerfile-blue)](aws-cli/Dockerfile)
[![GitHub Marketplace](https://img.shields.io/badge/GitHub-Marketplace-blue)](https://github.com/marketplace/actions/aws-cli-toolbox)
[![Docker Build](https://github.com/leplusorg/docker-aws-cli/actions/workflows/docker-build-push.yml/badge.svg?branch=main)](https://github.com/leplusorg/docker-aws-cli/actions?query=workflow:"Docker"+branch:main)
[![Action Test](https://github.com/leplusorg/docker-aws-cli/actions/workflows/action-test.yml/badge.svg?branch=main)](https://github.com/leplusorg/docker-aws-cli/actions?query=workflow:"Action%20Test"+branch:main)
[![Docker Stars](https://img.shields.io/docker/stars/leplusorg/aws-cli)](https://hub.docker.com/r/leplusorg/aws-cli)
[![Docker Pulls](https://img.shields.io/docker/pulls/leplusorg/aws-cli)](https://hub.docker.com/r/leplusorg/aws-cli)
[![Docker Version](https://img.shields.io/github/v/release/leplusorg/docker-aws-cli?sort=semver)](https://hub.docker.com/r/leplusorg/aws-cli)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/10078/badge)](https://www.bestpractices.dev/projects/10078)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/leplusorg/docker-aws-cli/badge)](https://securityscorecards.dev/viewer/?uri=github.com/leplusorg/docker-aws-cli)

## Rational

This image is based on the latest official
[public.ecr.aws/amazonlinux/amazonlinux](https://gallery.ecr.aws/amazonlinux/amazonlinux)
image. This image's default entrypoint is a shell (`bash`)
in which you can run not only `aws` but also other commands typically
useful when building a more advanced CI/CD pipeline. For example this
image includes the `jq` utility often very useful to process the
output of the `aws` command. The tool `cfn-policy-validator` is also
included to run IAM policies from a CloudFormation template through
IAM Access Analyzer checks.

Another significant difference with the official AWS images is that this
image is not running using the `root` user. Running as `root` should
not be necessary for CI/CD activities and it is considered a security
risk.

## Usage

To run the AWS CLI using this image:

```bash
docker run --rm -i leplusorg/aws-cli aws --version
```

## Use as a GitHub Action

This repository is also a GitHub Action, so you can run any of the tools
bundled in the image (`aws`, `cfn-policy-validator`, `jq`, `git`, `zip`,
`python`...) directly in a workflow, without writing your own `docker run`
command.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      # Required to assume an AWS role with OpenID Connect.
      id-token: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          # Don't leave the workflow token in .git/config, where the container
          # could read it from the mounted workspace.
          persist-credentials: false
      - uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739 # v6.3.3
        with:
          role-to-assume: arn:aws:iam::123456789012:role/my-role
          aws-region: us-east-1
      - name: Sync the site to S3
        uses: leplusorg/docker-aws-cli@384250cecaa65af9cae8ca12724797eb2f126fd1 # v2023.12.20261217
        with:
          args: aws s3 sync site/ s3://my-bucket/
```

The command runs against your checked-out repository (`$GITHUB_WORKSPACE`), as
the workflow's own user, so any files it produces are written back next to
your sources and owned by the runner user.

### AWS credentials

The container does not see the workflow's environment, except for the
following variables, which are forwarded to it when they are set:
`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`,
`AWS_REGION`, `AWS_DEFAULT_REGION`. These are the variables exported by
[`aws-actions/configure-aws-credentials`](https://github.com/aws-actions/configure-aws-credentials),
as in the example above, and you can also set them on the step with `env:`.
Prefer short-lived credentials (an IAM role assumed with OpenID Connect) over
long-lived access keys stored as secrets.

### Network access

Since the AWS CLI needs to reach AWS, the container has network access by
default (`network: default`). For commands that work offline, you can run them
hermetically with no network access:

```yaml
- name: Check the CLI version
  uses: leplusorg/docker-aws-cli@384250cecaa65af9cae8ca12724797eb2f126fd1 # v2023.12.20261217
  with:
    network: none
    args: aws --version
```

### Keeping the workflow token out of the container

The container only sees your workspace and the AWS variables listed above, not
the rest of the workflow's environment or secrets. However, `actions/checkout`
stores the workflow's `GITHUB_TOKEN` in `.git/config` by default, and that
file is inside the mounted workspace. You can keep the token out of reach in
either of these ways:

- **Recommended:** set `persist-credentials: false` on `actions/checkout`, as
  in the examples above, unless a later step needs to push with that token.
- Only grant the workflow the permissions it needs (such as `contents: read`
  in the example above), so that the token is of little use even if read.

### Choosing the version

The action runs the `leplusorg/aws-cli` image matching the release you pin it
to: `leplusorg/docker-aws-cli@v2027.1.0` runs image
`leplusorg/aws-cli:2027.1.0`. The action reads the version from its own code
(the [`VERSION`](VERSION) file, which is also what names each release), so
pinning to the release's full commit SHA works the same way and is the safest
option, since a SHA cannot be moved like a tag can. That is the form the
examples above use:

```yaml
- uses: leplusorg/docker-aws-cli@384250cecaa65af9cae8ca12724797eb2f126fd1 # v2023.12.20261217
```

Because the image version, the GitHub release and the Git tag are always the
same value, pinning the action gives you a reproducible tool set without any
extra configuration, and Dependabot or Renovate can update the pin (using the
trailing `# v2023.12.20261217` comment) with nothing else to keep in sync.

Versions are calendar versions, `YYYY.M.PATCH`: the image is released every
month with the package updates merged since the previous release, and the patch
number is only increased when a second release is needed in the same month.
Each release also moves the shorter `2027.1` and `2027` tags and `latest`,
which are convenient but not reproducible, so pin the full version.

A commit that is not a release (for example a branch, or `@main`) runs the
image named by its own `VERSION` file, which is normally the latest release
before it. If that version has not been released yet (for example on the pull
request that bumps `VERSION`), the action logs a warning and uses the `latest`
image instead. You can always select a specific tag explicitly with the
`version` input.

### Inputs

| Input     | Required | Default        | Description                                                                                                                  |
| --------- | -------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `args`    | yes      |                | Command to run inside the container. Interpreted by `/bin/sh`, so pipes, redirects and multiple commands work.               |
| `version` | no       | pinned release | Tag of the `leplusorg/aws-cli` image to run, e.g. `2027.1.0`.                                                                |
| `workdir` | no       | `.`            | Directory, relative to the workspace, in which to run the command.                                                           |
| `network` | no       | `default`      | Docker network mode. Set to `none` for a hermetic run of commands that work offline (see [Network access](#network-access)). |

### Action security

This action is designed to minimise supply-chain risk for its users:

- It runs a **released, version-tagged** image of `leplusorg/aws-cli`. A full
  version tag such as `2027.1.0` only ever points at the single build that was
  published for that release, so pinning the action to `@v2027.1.0` gives you a
  stable, reproducible image.
- The `args` input is passed to the container through an environment variable
  and is **never interpolated into the runner's shell**, so it cannot inject
  commands into the runner. Your command is only ever evaluated inside the
  sandboxed container.
- The container runs unprivileged (`--security-opt no-new-privileges`, mapped
  to the workflow user) and only receives the AWS variables listed in [AWS
  credentials](#aws-credentials), not the rest of the workflow's environment
  or secrets.

For the strongest guarantees, pin the action to the full commit SHA of a
release (see [Choosing the version](#choosing-the-version)) rather than to a
tag or to `@main`, and check out without persisting the workflow token (see
[Keeping the workflow token out of the
container](#keeping-the-workflow-token-out-of-the-container)).

Each `leplusorg/aws-cli` image is published and signed with
[Sigstore](#sigstore) by this repository's own workflow, and the released
image is exactly the build that was tested (it is not rebuilt on release).

### Requirements

The action uses Docker and therefore requires a Linux runner (for example
`ubuntu-latest`) with Docker available, which is the case for GitHub-hosted
Linux runners.

## Release schedule

A new version is released automatically every month, on the third Tuesday. At
14:21 UTC that day, a workflow opens a pull request that bumps the
[`VERSION`](VERSION) file to `YYYY.M.0` for the current month, and the pull
request merges itself once the required checks pass. The build of the merge
commit then publishes the image as `YYYY.M.0`, moves the `YYYY.M`, `YYYY` and
`latest` tags to it, and creates the `vYYYY.M.0` GitHub release. So the
release normally comes out the same day, later only if a check fails and has
to be fixed first.

Additional releases in the same month (`YYYY.M.1` and so on) are only made by
hand, when a fix cannot wait for the next monthly release.

The release notes include a "Security Fixes" section listing the
vulnerabilities the release fixes: the ones that
[OSV-Scanner](https://google.github.io/osv-scanner/) reports in the image of
the previous release but no longer in the new one. Both images are compared
through the SBOMs attached to them, scanned together against the same
vulnerability database. OSV has no data for Amazon Linux, so this section
covers the Python, Go and other language packages of the image but not its
Amazon Linux (rpm) packages.

Between releases, the `main` tag is rebuilt on every change to the `main`
branch and every Sunday (scheduled at 00:21 UTC, although GitHub may start it
later), so that it picks up the latest package updates. The weekly rebuild is
also tagged `nightly`. Both are moving tags, not releases, so they are not
recommended for pinning.

## Software Bill of Materials (SBOM)

To get the SBOM for the latest image (in SPDX JSON format), use the
following command:

```bash
docker buildx imagetools inspect leplusorg/aws-cli --format '{{ json (index .SBOM "linux/amd64").SPDX }}'
```

Replace `linux/amd64` by the desired platform (`linux/amd64`, `linux/arm64` etc.).

## Provenance

To get the provenance for the latest image (in JSON format), use the
following command:

```bash
docker buildx imagetools inspect leplusorg/aws-cli --format '{{ json .Provenance }}'
```

## Sigstore

[Sigstore](https://docs.sigstore.dev) is trying to improve supply
chain security by allowing you to verify the origin of an
artifact. You can verify that the image that you use was actually
produced by this repository. This means that if you verify the
signature of the Docker image, you can trust the integrity of the
whole supply chain from code source, to CI/CD build, to distribution
on Maven Central or wherever you got the image from.

You can use the following command to verify the latest image using its
sigstore signature attestation:

```bash
cosign verify leplusorg/aws-cli --certificate-identity-regexp 'https://github\.com/leplusorg/docker-aws-cli/\.github/workflows/.+' --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

The output should look something like this:

```text
Verification for index.docker.io/leplusorg/aws-cli:latest --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates

[{"critical":...
```

For instructions on how to install `cosign`, please read this [documentation](https://docs.sigstore.dev/cosign/system_config/installation/).

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Security

Please read [SECURITY.md](SECURITY.md) for details on our security policy and how to report security vulnerabilities.

## Code of Conduct

Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for details on our code of conduct.

## License

This project is licensed under the terms of the [LICENSE](LICENSE) file.
