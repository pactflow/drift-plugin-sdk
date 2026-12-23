# The Drift plugin guide

This guide is for people writing a Drift plugin. It describes each interface in the `drift:plugins` WIT, the data
Drift passes to it, and what Drift expects back. It is language-neutral: the SDK for your language covers how to
build a plugin in it.

Writing your own plugins is experimental. The interface and the SDKs can change between releases.

## Before you start

Read [How Drift Plugins Work](https://support.smartbear.com/swagger/docs/contract-testing/drift/concepts/how-drift-plugins-work/)
on the Drift documentation site first. It explains what a plugin is, what capabilities are, and how Drift chooses a
plugin. This guide does not repeat it.

To see working plugins, read:

- the Rust SDK's [`text-plugin`](../../sdks/rust/examples/text-plugin), the smallest complete plugin: a data format
  for `text/plain`;
- the [Drift plugin example](https://github.com/pactflow/drift-plugin-example), a walkthrough that builds a CSV data
  format and a WebSocket transport, and runs them in Drift.

## The guide

| Page | Read it when |
| --- | --- |
| [Plugin interface](plugin-interface.md) | You want the list of capabilities, interfaces and functions, and when Drift calls each one |
| [Values and results](values-and-results.md) | Always. Every call passes `data-value`s, and most return a `future-computation` |
| [Data formats](data-formats.md) | You are adding a content type, such as CSV or YAML |
| [Network transports](network-transports.md) | You are adding a protocol for AsyncAPI operations, such as WebSockets or MQTT |
| [Operation files](operation-files.md) | You are adding a specification format, such as a new API description language |
| [Datasets and values](datasets-and-values.md) | You are adding a test data file format, or values test cases can refer to |
| [The runtime](runtime.md) | You need configuration, logging, events, HTTP, a child process, the network or files |
| [Building, installing and debugging](building-and-debugging.md) | You have a `.plugin` file and want to run it in Drift |

## Versions

Three version numbers are kept apart: the SDK's, the WIT's (`drift:plugins`) and the Drift bundle's. This guide
describes WIT `1.0.0`, the version the SDKs in this repository target, and says where later versions differ. The
[compatibility table](../../README.md#compatibility) maps each WIT version to the first Drift bundle that implements it.

## What this guide does not cover

- The `operation-coverage` interface. It is in the WIT, but this guide does not describe it yet.
- `TESTCASE-FILE`, `DATA-VALIDATOR` and `TEST-LIFECYCLE` capabilities. They are in the WIT, but Drift does not
  support them.
