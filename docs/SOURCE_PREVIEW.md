# 0.3.0 source preview 10

Get the source archive and optional [prebuilt Wine tools](DEVELOPMENT.md#reuse-prebuilt-wine-tools)
from the [Preview 10 release](https://github.com/1JRobertson/bedrock-mac/releases/tag/v0.3.0-source.10).

## Changes since source preview 9

- Update the launcher and its Xodus dependencies to `rsa` 0.10.0 for the
  RSA timing side channel tracked by
  [GHSA-c38w-74pg-36hr](https://github.com/advisories/GHSA-c38w-74pg-36hr).
- Update `cookie` to 0.18.3 for
  [GHSA-8wcq-xq25-7fhm](https://github.com/advisories/GHSA-8wcq-xq25-7fhm).

This preview reuses the verified Wine tools and corresponding source from
[Preview 8](https://github.com/1JRobertson/bedrock-mac/releases/tag/v0.3.0-source.8).
The optional archive skips compiling Wine and its native dependencies.

If you build from an existing checkout, use the
[Xodus refresh steps](DEVELOPMENT.md#refresh-a-generated-source-checkout-after-a-dependency-update)
to rebuild the account helper with the updated lockfile.

Follow the [source setup instructions](../README.md#start-from-source). Setup
requires Apple Silicon, macOS 15 or later, Rosetta, internet, and a Microsoft
account that owns Minecraft for Windows. See [compatibility](COMPATIBILITY.md),
[binary release gates](RELEASE.md), and [upstream licenses](../THIRD_PARTY.md).
For setup failures, see [build troubleshooting](DEVELOPMENT.md#build-failures).

## Publication procedure

1. Select the reviewed merge commit containing these release notes and the
   maintenance fixes. Record its full SHA and final checks.
2. Verify `SOURCE-SHA256.txt`, export from that exact clean commit with
   `tools/export-source.py`, and run the source tests from the clean export.
3. Archive the exported directory as `bedrock-mac-0.3.0-source.10.tar.gz`.
   Inspect its exact file inventory and verify its SHA-256. Include the source
   inventory; exclude game files, runtime binaries, worlds and private logs.
4. Create annotated tag `v0.3.0-source.10` at the reviewed commit and a GitHub
   prerelease titled **0.3.0 source preview 10**. Attach the source and checksum,
   the verified Wine tools and their corresponding source and checksums.
   Record the commit, tests, and archive checksums in the release body.
5. Download the published archive and verify its bytes and inventory against the
   reviewed artifact. Preserve earlier previews and their tags as historical releases.

Publishing this source release does not install or update the local game,
change its saves, or qualify a binary app release.
