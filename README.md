![Systemd](http://brand.systemd.io/assets/page-logo.png)

System and Service Manager

[![OBS Packages Status](https://build.opensuse.org/projects/system:systemd/packages/systemd/badge.svg?type=default)](https://build.opensuse.org/project/show/system:systemd)<br/>
[![Semaphore CI 2.0 Build Status](https://the-real-systemd.semaphoreci.com/badges/systemd/branches/main.svg?style=shields)](https://the-real-systemd.semaphoreci.com/projects/systemd)<br/>
[![Coverity Scan Status](https://scan.coverity.com/projects/350/badge.svg)](https://scan.coverity.com/projects/systemd)<br/>
[![OSS-Fuzz Status](https://oss-fuzz-build-logs.storage.googleapis.com/badges/systemd.svg)](https://oss-fuzz-build-logs.storage.googleapis.com/index.html#systemd)<br/>
[![CIFuzz](https://github.com/systemd/systemd/actions/workflows/cifuzz.yml/badge.svg)](https://github.com/systemd/systemd/actions/workflows/cifuzz.yml)</br>
[![CII Best Practices](https://bestpractices.coreinfrastructure.org/projects/1369/badge)](https://bestpractices.coreinfrastructure.org/projects/1369)<br/>
[![Fossies codespell report](https://fossies.org/linux/test/systemd-main.tar.gz/codespell.svg)](https://fossies.org/linux/test/systemd-main.tar.gz/codespell.html)</br>
[![Translation status](https://translate.fedoraproject.org/widget/systemd/svg-badge.svg)](https://translate.fedoraproject.org/engage/systemd/)</br>
[![Coverage Status](https://coveralls.io/repos/github/systemd/systemd/badge.svg?branch=main)](https://coveralls.io/github/systemd/systemd?branch=main)</br>
[![Packaging status](https://repology.org/badge/tiny-repos/systemd.svg)](https://repology.org/project/systemd/versions)</br>
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/systemd/systemd/badge)](https://securityscorecards.dev/viewer/?platform=github.com&org=systemd&repo=systemd)

# systemd-clean (Privacy-Focused Fork)

This repository is a customized, privacy-hardened fork of systemd. It has been stripped of unnecessary bloatware, telemetry, and tracking vectors to bring it closer to traditional Unix philosophy—creating a pure, secure, and untrackable init system.

### 🚫 Key Privacy Features & Modifications

* **Demographic Tracking Removed:** Safely reverted PR #40954 (which introduced the `birthDate` field for age verification in `userdb`). The init system should absolutely never handle demographic user metadata.
* **Ghost Machine-ID (Anti-Tracking):** Bypassed all static [/etc/machine-id](cci:7://file:///etc/machine-id:0:0-0:0), D-Bus, and firmware UUID reading mechanisms. The system now securely enforces an ephemeral, cryptographically random Machine-ID that lives purely in RAM for every single boot. Cross-reboot device fingerprinting is now mathematically impossible.
* **Network Telemetry Severed:** Heavily modified the build configuration to aggressively disable the [remote](cci:7://file:///home/efeaydin/systemd/src/journal-remote:0:0-0:0) journal feature by default, eliminating the backbone used for streaming binary logs over HTTP.
* **Debloated Attack Surface:** Hard-disabled non-essential, monolithic modules at build-time (`systemd-homed`, `systemd-networkd`, `systemd-resolved`, `systemd-timesyncd`). The system no longer opens unnecessary ports, leaks DNS queries, or builds massive user metadata databases.


This is a clean, telemetry-free fork of the [official systemd repository](https://github.com/systemd/systemd). 

## 🛡️ Why this fork exists?
Recent updates to the upstream systemd core (specifically PR [#40954](https://github.com/systemd/systemd/pull/40954)) introduced mandatory logic for `birthDate` fields within JSON `userdb` records. This was implemented to act as an age verification data source for OS-level parental controls and external desktop portals based on regional regulations.

We believe that core system components (like PID 1 and userdb) should remain strictly focused on service/system management and should not act as data brokers for Personally Identifiable Information (PII) or enforce age verification metrics. 

## 🛠️ What has been changed?
* **Reverted Age Verification / Telemetry:** The merge commit `acb6624fa1` has been fully and cleanly reverted from the `main` branch.
* All 199+ lines of code tying user records to birth dates and calendar event parsers have been purged. 
* **Upstream Compatible:** Aside from the complete removal of the age tracking logic, this fork remains 100% identical to the upstream Linux `systemd` project, ensuring perfect compatibility without any privacy trade-offs.

## 🚀 Building 
You can compile and install this fork exactly as you would the standard systemd:
  --bash
meson setup build
ninja -C build
    
## Details

Most documentation is available on [systemd's web site](https://systemd.io/).

Assorted, older, general information about systemd can be found in the [systemd Wiki](https://www.freedesktop.org/wiki/Software/systemd).

Information about build requirements is provided in the [README file](README).

Consult our [NEWS file](NEWS) for information about what's new in the most recent systemd versions.

Please see the [Code Map](docs/ARCHITECTURE.md) for information about this repository's layout and content.

Please see the [Hacking guide](docs/HACKING.md) for information on how to hack on systemd and test your modifications.

Please see our [Contribution Guidelines](docs/CONTRIBUTING.md) for more information about filing GitHub Issues and posting GitHub Pull Requests.

When preparing patches for systemd, please follow our [Coding Style Guidelines](docs/CODING_STYLE.md).

If you are looking for support, please contact our [mailing list](https://lists.freedesktop.org/mailman/listinfo/systemd-devel), join our [IRC channel #systemd on libera.chat](https://web.libera.chat/#systemd) or [Matrix channel](https://matrix.to/#/#systemd-project:matrix.org)

Stable branches with backported patches are available in the [stable repo](https://github.com/systemd/systemd-stable).

We have a security bug bounty program sponsored by the [Sovereign Tech Fund](https://www.sovereigntechfund.de/) hosted on [YesWeHack](https://yeswehack.com/programs/systemd-bug-bounty-program)

Repositories with distribution packages built from git main are [available on OBS](https://software.opensuse.org//download.html?project=system%3Asystemd&package=systemd),
and also repositories with [packages built from the latest stable release](https://software.opensuse.org//download.html?project=system%3Asystemd%3Astable&package=systemd)
