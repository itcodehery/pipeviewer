This project is part of the **"Systems Engineering using Rust"** course by **Nathan Stocks** on the **Infosys Springboard** learning platform.

# Pipe Viewer

Pipe Viewer is a terminal-based tool designed to monitor the progress of data as it flows through a pipeline.

## The Problem

When processing large amounts of data using piped terminal commands, there is often no way to see the progress, throughput, or timing information. For example:

```bash
cat hugefile | bzip2 > /dev/null
```

In the command above, you have no visibility into how much data has been processed or how fast it's moving.

## The Solution

Pipe Viewer acts as a "transparent" pipe that passes data from `stdin` to `stdout` while displaying real-time statistics to `stderr`.

```bash
cat hugefile | target/debug/pipeviewer | bzip2 > /dev/null
12371294 0:00:04 [32714799b/s]
```

## Features

- **Progress Monitoring**: Tracks the total number of bytes passed through the pipe.
- **Timer**: Shows how long the data has been flowing.
- **Throughput Calculation**: Displays the current data transfer rate (bytes per second).

## Getting Started

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (2024 edition or later)

### Building

To build the project, run:

```bash
cargo build --release
```

The binary will be available at `target/release/pipeviewer`.

