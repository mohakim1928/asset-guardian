# asset-guardian

A robust Go system for tracking, processing, and auditing system assets, defining operational pipelines, and securely handling data integrity across endpoints.

Asset Guardian provides the infrastructure necessary to monitor system resources, audit configurations, define automated operational workflows, and ensure secure data handling throughout the system lifecycle.

## Features

*   **Asset Tracking and Detection:** Advanced modules for detecting and identifying system assets, including utilizing Linux syscall capabilities.
*   **Operational Pipelines:** Define and execute defined operational pipelines to systematically process asset data.
*   **Data Integrity & Auditing:** Securely handle data using dedicated core structures and audit logs, ensuring complete data integrity across all endpoints.
*   **Data Persistence:** Implements dedicated data store implementations (`webhook_store_impl`) for persistent and reliable storage of tracking data.
*   **System Configuration:** Utilizes layered TOML configurations (`zero_native.toml`, `module_config.toml`) for defining system specifics and operational parameters.
*   **API Endpoints:** Supports necessary logic and versioning methods for command-line interaction (`cmd_logic`, `cmd_version`).
*   **Network Communication:** Integrated handling for complex external communications, including specific transport definitions (`transport_llmhttp`).

## Installation

### Prerequisites

*   Go (Go 1.x required)

### Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/mohakim1928/asset-guardian.git
    cd asset-guardian
    ```

2.  **Initialize Go Modules:**
    Ensure the dependencies are set up for the Go environment.
    ```bash
    go mod init asset-guardian
    go mod tidy
    ```

## Usage

The core functionality is delivered through modularized components built around core processing and asset handling:

*   **Asset Handling:** Utilize components like `asset_handler` and `process_handling` to manage the lifecycle and state transitions of system assets.
*   **Pipeline Execution:** Define the operational sequence and execution steps through established pipelines and weekly consolidation routines.
*   **Data Ingestion:** Modules focus on parsing raw data (such as tar archives) and handling structured data (`json_builder`).
*   **Audit and Review:** Components facilitate secure logging, defining metadata (`frontmatter`), and providing mechanisms for security audits (`hub_security_audit`).

System operational setup should start by defining configuration parameters in the TOML files and implementing the core asset detection and storage routines provided by the `src/core` package.