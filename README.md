Bitcoin Knobs SHA256
====================

<!-- ks:charter -->
**Bitcoin Knobs SHA256** is a Bitcoin full node for the SHA256 (Bitcoin) chain: Bitcoin Core with a series of stricter relay
and mining policy patches on top. Most of those patches come from Bitcoin Knots, by Luke Dashjr and the Knots
contributors, and are carried here with their original authorship. Consensus is identical to Bitcoin Core: this node
accepts every block Bitcoin Core accepts and rejects nothing Bitcoin Core accepts — Bitcoin Core is the system of
record for consensus. What differs is *policy*: what the node relays and what it mines follow stricter defaults (spam
filters, fee floors, conservative block templates). Every default has a one-flag override and `-corepolicy=1` restores
Bitcoin Core's policy. Nothing from BIP110/RDTS or the BLAKE2b proof-of-work change is included, and this project will
never propose a soft fork, hard fork, or leave the SHA256 chain.

Bitcoin Knobs SHA256 is an independent project. It is not affiliated with or endorsed by Bitcoin Knots or Luke Dashjr. Until
December 2026 it was called "Bitcoin Knots SHA256"; it was renamed at Luke Dashjr's request.
<!-- /ks:charter -->

Signed, reproducible release binaries: <https://github.com/paulscode/knots-sha256/releases>

What is Bitcoin Knobs SHA256?
----------------------

Bitcoin Knobs SHA256 connects to the Bitcoin peer-to-peer network to download and fully
validate blocks and transactions. It also includes a wallet and graphical user
interface, which can be optionally built.

Further information about Bitcoin Knobs SHA256 is available in the [doc folder](/doc).

License
-------

Bitcoin Knobs SHA256 is released under the terms of the MIT license. See [COPYING](COPYING) for more
information or see https://opensource.org/licenses/MIT.

Development Process
-------------------

Development of Bitcoin's reference software takes place in [Bitcoin Core](https://github.com/bitcoin/bitcoin).
Bitcoin Knobs SHA256 follows each Core release and carries its policy patch series on top; most of those patches come from
[Bitcoin Knots](https://github.com/bitcoinknots/bitcoin), with their authors' names kept on every commit.

Report problems specific to Bitcoin Knobs SHA256 in [this repository's issue tracker](https://github.com/paulscode/knots-sha256/issues), not to Bitcoin Core or
Bitcoin Knots. Security issues: see [SECURITY.md](SECURITY.md).

Testing
-------

Testing and code review is the bottleneck for development; we get more pull
requests than we can review and test on short notice. Please be patient and help out by testing
other people's pull requests, and remember this is a security-critical project where any mistake might cost people
lots of money.

### Automated Testing

Developers are strongly encouraged to write [unit tests](src/test/README.md) for new code, and to
submit new unit tests for old code. Unit tests can be compiled and run
(assuming they weren't disabled during the generation of the build system) with: `ctest`. Further details on running
and extending unit tests can be found in [/src/test/README.md](/src/test/README.md).

There are also [regression and integration tests](/test), written
in Python.
These tests can be run (if the [test dependencies](/test) are installed) with: `build/test/functional/test_runner.py`
(assuming `build` is your build directory).

The CI (Continuous Integration) systems make sure that every pull request is tested on Windows, Linux, and macOS.
The CI must pass on all commits before merge to avoid unrelated CI failures on new pull requests.

### Manual Quality Assurance (QA) Testing

Changes should be tested by somebody other than the developer who wrote the
code. This is especially important for large or high-risk changes. It is useful
to add a test plan to the pull request description if testing the changes is
not straightforward.

Translations
------------

Changes to translations as well as new translations can be submitted to
[Bitcoin Core's Transifex page](https://explore.transifex.com/bitcoin/bitcoin/).

Translations are periodically pulled from Transifex and merged into the git repository. See the
[translation process](doc/translation_process.md) for details on how this works.

**Important**: We do not accept translation changes as GitHub pull requests because the next
pull from Transifex would automatically overwrite them again.
