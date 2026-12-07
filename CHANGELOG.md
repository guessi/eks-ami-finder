<!-- markdownlint-disable -->

# v1.19.0 / 2026-12-07

* Build with go1.27.3
* Bump actions version
* Bump dependencies

# v1.18.0 / 2026-10-22

* Build with go1.27.3
* Bump dependencies

# v1.17.0 / 2026-10-05

* Set default version to 1.37
* Build with go1.26.8
* Bump dependencies

# v1.16.0 / 2026-07-26

* Fix release date matching for Windows AMIs
* Fix EC2 endpoint check for cn and iso regions
* Reject Windows Server 2016 for Kubernetes 1.24 or newer
* Sort AMIs by creation date before limiting results
* Improve owner id and Kubernetes version checks
* Print debug info even when no AMI found
* Add unit tests for search helpers
* Build with go1.26.5
* Bump dependencies

# v1.15.0 / 2026-06-04

* Set default version to 1.36
* Bump dependencies
* Build with go1.26.4
* Comment out ME regions

# v1.14.0 / 2026-05-14

* Bump dependencies
* Add missing `us-gov-east-1` and `us-gov-west-1` support

# v1.13.0 / 2026-02-07

* Bump dependencies
* Release new version to address new CVE - https://pkg.go.dev/vuln/GO-2026-4433

# v1.12.0 / 2026-01-28

* Set default version to 1.35
* Bump dependencies

# v1.11.0 / 2026-01-16

* Add support for `WINDOWS_CORE_2025_x86_64`
* Add support for `WINDOWS_FULL_2025_x86_64`
* Enhanced input validation
* Bump dependencies

# v1.10.0 / 2026-01-01

* Add support for `BOTTLEROCKET_x86_64_NVIDIA_FIPS`
* Add support for `BOTTLEROCKET_ARM_64_NVIDIA_FIPS`
* Bump dependencies

# v1.9.0 / 2025-12-03

* Fix region support for `ap-southeast-2`
* Add region support for `ap-east-2`

# v1.8.0 / 2025-11-29

* Bump dependencies

# v1.7.0 / 2025-11-09

* Improve error messages with version hints
* Fix Kubernetes version validation
* Fix AMI pagination issue
* Bump dependencies

# v1.6.0 / 2025-10-06

* Set default version to 1.34
* Bump dependencies

# v1.5.0 / 2025-09-10

* Bump dependencies

# v1.4.0 / 2025-09-07

* Update region support for `ap-southeast-6`
* Built with golang 1.25
* Bump dependencies

# v1.3.1 / 2025-08-18

* Built with golang 1.24.6
* Bump dependencies

# v1.3.0 / 2025-06-20

* Support for Auto Mode AMI search

# v1.2.2 / 2025-06-10

* Fix incorrect AMI returns for `BOTTLEROCKET_ARM_64_FIPS`
* Allow passing `--timeout` to avoid command running too long
* Early exit if EC2 endpoint not reachable for target region
* Fix multiple logic handling issues

# v1.2.1 / 2025-06-08

* Fix missing `me-central-1` setup for AL2/AL2023-based AMI

# v1.2.0 / 2025-06-06

* Update region support for `ap-east-2`

# v1.1.0 / 2025-05-30

* Set default version to 1.33
* Set default AMI_TYPE as `AL2023_x86_64_STANDARD`
* Allow user to search deprecated Windows Server 2016 based AMIs
* Make error messages understandable to fools

# v1.0.22 / 2025-05-28

* Update region support for `ap-southeast-7` and `mx-central-1`

# v1.0.21 / 2025-05-22

* Add support for `AL2023_ARM_64_NVIDIA`
* Fix incorrect ami filter for `AL2023_x86_64_NVIDIA`
* Migrate to `github.com/urfave/cli/v3`
* Bump dependencies

# v1.0.20 / 2025-04-04

* Extend support for `BOTTLEROCKET_ARM_64_FIPS` and `BOTTLEROCKET_x86_64_FIPS`
* Build with golang 1.24
* Dependencies update

# v1.0.19 / 2025-01-24

* Set default version to 1.32

# v1.0.18 / 2024-12-27

* Biuld with golang 1.23
* Minor code refactoring
* Dependencies update

# v1.0.17 / 2024-12-16

* Dependencies update

# v1.0.16 / 2024-09-30

* Set default version to 1.31
* Dependencies update
* Extend support for AL2023_x86_64_NEURON and AL2023_x86_64_NVIDIA

# v1.0.15 / 2024-09-09

* Dependencies update
* Extend support for all AMI TYPEs (AL2/AL2023/BOTTLEROCKET/WINDOWS)

# v1.0.14 / 2024-08-02

* Add support for new region - Kuala Lumpur (ap-southeast-5)
* Dependencies update

# v1.0.13 / 2024-06-24

* Add support for AL2023 based AMI searching

# v1.0.12 / 2024-06-15

* Set default version to 1.30
* Dependencies update

# v1.0.11 / 2024-03-24

* Biuld with golang 1.22
* Dependencies update

# v1.0.10 / 2024-02-18

* Implement sub-command "version"

# v1.0.9 / 2024-02-16

* Include "Architecture" info
* Dependencies update

# v1.0.8 / 2024-02-02

* Loosen check for `--release-date` input
* Dependencies update

# v1.0.7 / 2024-01-27

* Support new region - Calgary (ca-west-1)
* Set default version to 1.29
* Dependencies update

# v1.0.6 / 2024-01-07

* Dependencies update

# v1.0.5 / 2023-11-20

* Introduce `--max-results` flag
* Add paginator support for DescribeImages()
* Include `DeprecationTime` info in the output

# v1.0.4 / 2023-10-12

* Set default version to 1.28

# v1.0.3 / 2023-10-12

* Biuld with golang 1.21
* Dependencies update

# v1.0.2 / 2023-08-08

* Identical with v1.0.1

# v1.0.1 / 2023-08-08

* Dependencies update

# v1.0.0 / 2023-05-13

* Initial Release
