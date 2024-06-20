# tpm-oraclet

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Description

TPM-Oraclet is an agent-based service designed to provide a unified platform for coordinating TPM-backed hardware capabilities, managing complex asset flow, and continuously monitoring system state integrity using configurable rule evaluation.

It serves as a robust system for organizations requiring verifiable tracking of hardware assets and ensuring the security context of the underlying platform via measurement capabilities facilitated by Trusted Platform Modules (TPM).

## Features

- **TPM Capability Coordination:** Agents designed to interact with and coordinate capabilities backed by Trusted Platform Modules.
- **Asset Flow Management:** System for tracking and managing the flow state of hardware and digital assets.
- **State Integrity Monitoring:** Continuous evaluation of system states against predefined rules to monitor for integrity drift and anomalies.
- **Configurable Rule Evaluation:** Highly customizable rule engine allowing granular definition and monitoring of security and operational states.
- **Agent Architecture:** Modular design using internal agents (`asset_handler`, `coordinator`, `builder`) orchestrated across a network.
- **Network & Integration:** Comprehensive handling of external communications and integrations, including REST interfaces, MCP, and CVE handling.
- **Data Persistence:** Mechanisms for reliable asset tracking and relation extraction (e.g., Postgres).

## Architecture Highlights

TPM-Oraclet operates on an agent-based model where individual agents interact with a central `Coordinator` for state updates and rule enforcement. The system leverages specialized components for data handling, networking, and core rule execution, ensuring modularity and testability.

**Key Systems:**

*   **Core Coordination:** The `coordinator` manages the flow of assets and state transitions, while the `evaluator` constantly monitors system metrics against defined rules.
*   **Hardware Layer:** Utilizes interaction strategies via specialized handlers for hardware communication, such as an MCP handler and generic TPM interface management.
*   **Data Layer:** Facilitates persistence of asset relationships and operational metadata through various database integration schemes.

## Setup and Installation

As a Go project, tpm-oraclet can be built and run via standard Go tooling.

### Prerequisites

- Go (version specified in `go_mod.go`)

### Installation

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/thedungeater129/tpm-oraclet.git
   cd tpm-oraclet
   ```

2. **Set up Dependencies:**
   ```bash
   go mod tidy
   ```

### Usage

The services are initiated by compiling the relevant entry points. Further specific deployment instructions are contained within the associated configuration or API documentation files. All functional checks, including agent interaction, rule testing, and data normalization, are handled by dedicated test suites located in the `./tests` directory.