<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" alt="Shrestha Pandey" width="100%"></picture>

I fix bugs in open source, mostly in security scanners and scientific tools, and build software where being wrong is expensive.

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-merged-dark.svg"><img src="assets/h-merged-light.svg" alt="Merged upstream"></picture></h2>

### <img src="assets/node-cve-bin-tool.svg" alt="" width="18" height="18"> [ossf/cve-bin-tool](https://github.com/ossf/cve-bin-tool)

Finds known vulnerabilities in binaries and dependency lists.

- [#6259](https://github.com/ossf/cve-bin-tool/pull/6259) Scan packages listed in files pulled in with `-r` in requirements.txt. They were skipped before.
- [#6269](https://github.com/ossf/cve-bin-tool/pull/6269) Apply `replace` directives in go.mod, so the version reported is the one Go builds.
- [#6270](https://github.com/ossf/cve-bin-tool/pull/6270) Stop reporting `pkg @ git+https://…` requirements as the latest PyPI version.
- [#6271](https://github.com/ossf/cve-bin-tool/pull/6271) Follow extras on packages already resolved. `requests` followed by `requests[socks]` missed PySocks.
- [#6280](https://github.com/ossf/cve-bin-tool/pull/6280) Warn when the NVD data feed is more than 3 days old.
- [#6310](https://github.com/ossf/cve-bin-tool/pull/6310) Stop `csv2cve` from reading its own `-o` output file as an input.

### <img src="assets/node-hls4ml.svg" alt="" width="18" height="18"> [fastmachinelearning/hls4ml](https://github.com/fastmachinelearning/hls4ml)

Machine learning on FPGAs. All four are in the PyTorch converter.

- [#1711](https://github.com/fastmachinelearning/hls4ml/pull/1711) Expand PReLU weights to one per element. The generated code read past the end of the weight array.
- [#1708](https://github.com/fastmachinelearning/hls4ml/pull/1708) Make `squeeze` remove only dimensions of size 1. It was removing the wrong ones.
- [#1701](https://github.com/fastmachinelearning/hls4ml/pull/1701) Reject LayerNorm over several dimensions, which converted without an error and gave wrong output.
- [#1692](https://github.com/fastmachinelearning/hls4ml/pull/1692) Accept `start_dim` and `end_dim` as keywords in `flatten`.

### <img src="assets/node-beam.svg" alt="" width="18" height="18"> [apache/beam](https://github.com/apache/beam)

Batch and streaming data processing.

- [#42281](https://github.com/apache/beam/pull/42281) Fix `IntervalWindow.intersects()` in the Python SDK, which returned True for windows that do not overlap.

### <img src="assets/node-grype.svg" alt="" width="18" height="18"> [anchore/grype](https://github.com/anchore/grype)

Vulnerability scanner for container images and filesystems.

- [#4033](https://github.com/anchore/grype/pull/4033) Read `00` in a JVM version as 0. `25.0.00.0.3` was being cut to `25.0`.

### <img src="assets/node-unifiedlogs.svg" alt="" width="18" height="18"> [mandiant/macos-UnifiedLogs](https://github.com/mandiant/macos-UnifiedLogs)

Parser for Apple Unified Logs, in Rust.

- [#188](https://github.com/mandiant/macos-UnifiedLogs/pull/188) Stop chunk readers after an error instead of repeating it forever, and cap how much memory an LZ4 chunkset can ask for.

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-open-dark.svg"><img src="assets/h-open-light.svg" alt="Open now"></picture></h2>

[Pull requests waiting for review](https://github.com/search?type=pullrequests&q=author%3Ashrestha-droid+is%3Apr+is%3Aopen+-user%3Ashrestha-droid) · [Everything merged so far](https://github.com/search?type=pullrequests&q=author%3Ashrestha-droid+is%3Apr+is%3Amerged+-user%3Ashrestha-droid)

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-work-dark.svg"><img src="assets/h-work-light.svg" alt="Selected work"></picture></h2>

<a href="https://www.zerotrustvault.in"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/vault-dark.svg"><img src="assets/vault-light.svg" alt="Zero-Trust Vault" width="100%"></picture></a>

**Zero-Trust Vault.** Encrypts seed phrases, wills and files in the browser, and can split the key into shards so that any K of N open it. Beta, not independently audited.<br>[Live](https://www.zerotrustvault.in) · [Code](https://github.com/shrestha-droid/zero-trust-vault-v2)

<a href="https://shrestha-droid.github.io/ring0/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ring0-dark.svg"><img src="assets/ring0-light.svg" alt="RING0" width="100%"></picture></a>

**RING0.** An operating systems simulator for CPU scheduling, page replacement, deadlock and synchronization. Any scenario can be shared as a link.<br>[Live](https://shrestha-droid.github.io/ring0/) · [Code](https://github.com/shrestha-droid/ring0)

<a href="https://shrestha-droid.github.io/kakeya-records/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/kakeya-dark.svg"><img src="assets/kakeya-light.svg" alt="Kakeya Records" width="100%"></picture></a>

**Kakeya Records.** Thin-triangle Kakeya constructions with a smaller area than the published values I compared against at N = 32, 64 and 128. Found by directing an AI research agent, checked in exact rational arithmetic.<br>[Live](https://shrestha-droid.github.io/kakeya-records/) · [Code](https://github.com/shrestha-droid/kakeya-records)

<a href="https://blink-102.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/blink-dark.svg"><img src="assets/blink-light.svg" alt="Blink 102" width="100%"></picture></a>

**Blink 102.** Flips between dates of NASA SPHEREx images in 102 infrared colours to show what moved. Built by a team of five at NASA Space Apps 2026.<br>[Live](https://blink-102.vercel.app) · [Code](https://github.com/shrestha-droid/blink-102)

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-links-dark.svg"><img src="assets/h-links-light.svg" alt="Portfolio and CV"></picture></h2>

[Portfolio](https://sp-sys-portfolio.vercel.app) · [CV](https://sp-sys-portfolio.vercel.app/cv.html) · [CV as PDF](https://sp-sys-portfolio.vercel.app/Shrestha-Pandey-CV.pdf)
