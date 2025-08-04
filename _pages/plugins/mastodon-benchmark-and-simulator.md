---
title: Mastodon Benchmark and Simulator
categories: [3D, Visualization, Tracking]
artifact: [org.mastodon:mastodon-benchmark, org.mastodon:mastodon-simulator]
---

## Installation

The installation is realized by enabling `Mastodon` itself, `Mastodon-Benchmark`
and/or `Mastodon-Simulator` update sites in Fiji. Note that the benchmark will
bring its version of BigDataViewer, a version extended with pieces of code to
communicate with the benchmark after a particular rendering request is finished.
This will override the `BigDataViewer-core.jar` library in Fiji, and would thus
affect all BigDataViewer-based applications inside that Fiji.

## Introduction

While each project (the benchmark and the simulator) can work independently of the other,
they were developed to complement each other. In particular, the simulator was supposed
to create Mastodon projects showing lineages of controlled sizes, spot geometries/layouts,
trajectory motifs, etc. It was initially supposed to generate test datasets using which
Mastodon could be benchmarked. The benchmark operates on any given Mastodon project, and
using its special language, it instructs Mastodon's BigDataViewer and Trackscheme Views to
adjust to various views, and their reaction times are measured, which is the purpose of
the benchmark.

## How to Use

Please refer to the particular repositories where more detailed and up-to-date information can be found:

- [Mastodon-Benchmark repository](https://github.com/mastodon-sc/mastodon-benchmark)
- [Mastodon-Simulator repository](https://github.com/mastodon-sc/mastodon-simulator)

