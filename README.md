# system-state-keeper

A Go-based service orchestrating state management, data persistence, and operational monitoring for distributed applications.

`system-state-keeper` is a robust system designed to maintain a comprehensive, persistent understanding of the operational state across distributed services. It serves as a central orchestrator, utilizing powerful state tracking, diverse persistence layers (including PostgreSQL and SQLite), and real-time health monitoring capabilities.

## ✨ Features

*   **State Orchestration:** Centralized management of application states and system configurations.
*   **Data Persistence:** Supports flexible data storage mechanisms, including relations-based persistence (PostgreSQL) and device-specific persistence (SQLite).
*   **Operational Monitoring:** Includes capabilities to calculate uptime, monitor service health (e.g., HPA health), and handle system alerts.
*   **Smart Data Extraction:** Features utility tools for complex pattern recognition, such as HTML matching, regex, and custom lookalike pattern matching.
*   **Networking:** Handles internal and external communication via custom protocols (e.g., Protobuf MCP, UNIX syscall interfaces).
*   **Infrastructure Management:** Defined by Terraform files (`main.tf`, `infrastructure.tf`), enabling managed, reproducible deployment of the environment.
*   **Robust Testing:** Extensive unit and integration test suites ensure reliable state management and core logic.

## 🚀 Setup

### Prerequisites

*   Go (1.18+)
*   Terraform

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jsloprey198/system-state-keeper.git
    cd system-state-keeper
    ```

2.  **Dependency Management (if requirements were added):**
    Run standard Go dependency commands:
    ```bash
    go mod tidy
    ```

3.  **Infrastructure Setup:**
    The repository is deployed alongside its infrastructure definition for context:
    ```bash
    # Use Terraform to provision required infrastructure
    terraform init
    terraform plan
    # Follow output to apply infrastructure
    # terraform apply
    ```

## 🔧 Usage

The `system-state-keeper` service is designed to run as a background orchestrator collecting state data and processing operational events:

1.  **Initialization:** Define the infrastructure state using the `infrastructure.tf` files and provision necessary persistence layers using Go logic interacting with PostgreSQL or SQLite stores.
2.  **State Collection:** Core state variables are captured using services like `replicate_count_loop.go` and state handlers.
3.  **Monitoring:** The application monitors health signals and utilizes uptime calculators to assess service availability.
4.  **Event Handling:** The system manages event handling, including real-time alert processing and data extraction from raw inputs using utilities like `html_matcher.go` and pattern detection.
5.  **Execution:** Start the main service orchestrated by `main.go` or `src/supervisor.go` to begin continuous operation and monitoring loops.

## 🤝 Contributing

We welcome contributions to enhance state management features, monitoring integrations, and utility functions. Please ensure all changes include comprehensive test coverage defined in the repository.

To contribute, fork the repository and push your changes to the `main` branch. Make sure your commit message clearly describes the changes.

## 📄 License

This project is licensed under [MIT License](LICENSE).