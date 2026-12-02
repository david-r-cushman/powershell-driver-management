# 0001 - PowerShell 7.6 .NET SDK Runtime

## Status

Accepted

## Context

The project used PowerShell 7.4, an Ubuntu 22.04 CI runner, and a
PowerShell-team container image. PowerShell 7.4 is out of support, and those
PowerShell-specific images are no longer maintained.

The project requires a supported, reproducible Linux development and validation
environment while its ConfigMgr and driver-management operations remain
Windows-specific.

## Decision

Use PowerShell 7.6 LTS as the supported development and CI baseline.

Build the Dev Container from the digest-pinned .NET 10 SDK Ubuntu 24.04 image
used by `pwsh-dev-template`, and run CI on Ubuntu 24.04. The container and CI
both verify the PowerShell 7.6 major and minor version.

## Alternatives Considered

Continue using PowerShell 7.4 and Ubuntu 22.04: rejected because the runtime
and container image are no longer supported.

Use unpinned .NET SDK tags: rejected because image drift weakens
reproducibility.

Move ConfigMgr operations to Linux: rejected because they require Windows.

## Consequences

Development and CI use the supported PowerShell 7.6 LTS baseline.

The Linux Dev Container and CI validate cross-platform script quality; actual
driver-management operations continue to require Windows.
