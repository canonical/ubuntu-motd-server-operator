# `ubuntu-motd-server` operator

The `ubuntu-motd-server` operator is a [Juju](https://juju.is/) [charm](https://documentation.ubuntu.com/juju/3.6/reference/charm/) that deploys and manages the Ubuntu MOTD server on Kubernetes. The server provides Ubuntu Message Of The Day (MOTD) content to Ubuntu systems.

The charm runs the server as a Flask application and manages its configuration through Juju. You define the files to serve in the `files` configuration option, including version-, architecture-, and cloud-specific MOTD files. The server selects the most specific `index` file for each client from its `User-Agent` header, and the charm provides an `ingress` integration to expose it.

It is tested on [Canonical Kubernetes](https://ubuntu.com/kubernetes) and is intended for DevOps and SRE teams that manage Ubuntu deployments and need to control the MOTD their systems receive.

## In this documentation

| | |
| --- | --- |
| **Get started** | [Deploy the MOTD server charm](tutorial/getting-started.md) |
| **Deployment** | [Configurations](reference/configurations.md) \| [Integrations](reference/integrations.md) |
| **Operations** | [Upgrade the charm](how-to/upgrade.md) |
| **Design** | [Architecture overview](reference/architecture-overview.md) \| [Charm architecture](reference/charm-architecture.md) |
| **Security** | [Security overview](explanation/security.md) |

## How this documentation is organized

This documentation uses the [Diátaxis documentation structure](https://diataxis.fr/).

* The [tutorial](tutorial/getting-started.md) takes you step-by-step through deploying and configuring the Ubuntu MOTD server charm.
* The how-to guides cover practical tasks for the charm, such as [upgrading to a new revision](how-to/upgrade.md) and [contributing to the project](how-to/contribute.md).
* [Reference](reference/architecture-overview.md) provides technical details about the charm's [configurations](reference/configurations.md), [integrations](reference/integrations.md), and [charm architecture](reference/charm-architecture.md).
* [Explanation](explanation/security.md) provides background on how the Flask-based application is maintained when security fixes are released.
* The [release notes](release-notes/landing-page.md) and [changelog](changelog.md) record changes in each charm revision.

## Contributing to this documentation

Documentation is an important part of this project, and we take the same open-source approach
to the documentation as the code. As such, we welcome community contributions, suggestions, and
constructive feedback on our documentation.
See [How to contribute](how-to/contribute.md) for more information.

If there's a particular area of documentation that you'd like to see that's missing, please
[file a bug](https://github.com/canonical/ubuntu-motd-server-operator/issues).

## Project and community

The `ubuntu-motd-server` operator is a member of the Ubuntu family. It's an open-source project that warmly welcomes community
projects, contributions, suggestions, fixes, and constructive feedback.

### Governance and policies

* [Code of conduct](https://ubuntu.com/community/docs/ethos/code-of-conduct)

### Get involved

* [File a bug](https://github.com/canonical/ubuntu-motd-server-operator/issues)
* Get support through the [Discourse forum](https://discourse.charmhub.io/)
* Join our [online chat](https://matrix.to/#/#charmhub-charmdev:ubuntu.com)
* [Contribute](how-to/contribute.md)

### Releases

* [Release notes](release-notes/landing-page.md)
* [Changelog](changelog.md)

Thinking about using the `ubuntu-motd-server` operator for your next project?
[Get in touch](https://matrix.to/#/#charmhub-charmdev:ubuntu.com)!

## Contents

1. [Tutorial](tutorial/getting-started.md)
1. [How-to](how-to)
  1. [Upgrade](how-to/upgrade.md)
  1. [Contribute](how-to/contribute.md)
1. [Reference](reference)
  1. [Configurations](reference/configurations.md)
  1. [Integrations](reference/integrations.md)
  1. [Architecture overview](reference/architecture-overview.md)
  1. [Charm architecture](reference/charm-architecture.md)
1. [Explanation](explanation)
  1. [Security](explanation/security.md)
1. [Release notes](release-notes/landing-page.md)
1. [Changelog](changelog.md)
