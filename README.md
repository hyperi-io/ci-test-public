# ci-test-public

A hyperi-ci test fixture. Public repos run on GitHub-hosted runners, so these scenarios catch differences between those images and the private ARC runners.

- `scenarios/ci-test-public-rust-app`: Rust with librdkafka from apt, built for x86_64 and aarch64, plus a container.
- `scenarios/ci-test-public-python-app`: Python with uv, plus a container.

The fleet sweep in [hyperi-ci](https://github.com/hyperi-io/hyperi-ci) runs both. Nothing here is published to a public registry.
