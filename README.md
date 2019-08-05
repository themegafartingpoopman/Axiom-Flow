# Axiom-Flow

A robust engine designed for defining and governing operational state, ensuring protocol integrity, and managing structured data flow validation within complex systems. Axiom-Flow provides the foundational logic for state management, consensus mechanisms, and data handling essential for building reliable, structured applications.

## Features

*   **Operational State Management:** Core functionality for defining, tracking, and persisting complex operational states using structured data models (`glean_state`, `storage_config`).
*   **Protocol Integrity:** Implements sophisticated consensus logic and validation tools (`consensus_logic`, `completeness_gate`) to ensure that data flows adhere to predefined protocol rules.
*   **Structured Data Flow:** Manages message brokering and defines various channel types (`message_broker`, `channel_types`) for controlled data interaction.
*   **Policy and Sandbox Enforcement:** Provides mechanisms for building structured policies and validating permissions through sandbox policies and externalized state references (`sandbox_policy_builder`, `externalized_state`).
*   **Analysis and Parsing:** Includes utilities for parsing project structure and grammatical types (`nom_parser`, `project_structure_analysis`) to ensure input data accuracy.
*   **Data Utilities:** Offers specialized utility calculations for metrics, size tracking, and statistical gauges.
*   **Client Interaction:** Handles data access, key building, and rate limiting to manage interactions with external systems (`rate_limited_client`, `edge_key_builder`).

## Setup

Axiom-Flow is structured to integrate deeply with modern development pipelines, leveraging containerization for deployment.

### Prerequisites

*   Rust Toolchain
*   Docker

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/themegafartingpoopman/Axiom-Flow.git
    cd Axiom-Flow
    ```

2.  Build and run the Docker image:
    ```bash
    docker build -t axiom-flow .
    docker run -d --name axiom-flow axiom-flow
    ```

## Core Components

The system is organized around core modules handling state, communication, and analytical utilities:

*   **`src/core`**: Contains the core engine logic, including state definition (`glean_state`), consensus handling (`consensus_logic`), object extensions, and resource allocation (`node_allocator`).
*   **`src/api`**: Manages external communication via message brokers and defines endpoints (`message_broker`, `api_handler`).
*   **`src/db`**: Handles persistence logic for structured data and state storage (`disk_io`, `cookie_jar`).
*   **`src/parser`**: Tools for handling textual input and enforcing grammar rules, enabling project structure and syntax analysis.