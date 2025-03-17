# flowscape-builder

A specialized framework for defining contextual flows, performing geometric builds, and managing background agent execution services.

## Description

`flowscape-builder` is an advanced system designed for defining complex contextual workflows (flows). It integrates geometric builders to render space, configures internal flows, and manages the execution of background agent services, providing a robust backbone for context-aware design and generation processes.

## Features

*   **Contextual Flow Definition:** Allows users to define and manage complex operational flows based on specific contexts.
*   **Geometric Builds:** Provides core functionality for performing geometric calculations and builds, focusing on detailed outputs (such as DXF geometry).
*   **Agent Service Management:** Implements services for executing background agent tasks, enabling complex operations to run autonomously.
*   **Dynamic Configuration:** Tools for configuring settings, managing flow parameters, and suggesting model configurations.
*   **Rendering & Output:** Capabilities for generating visual representations, including SVG and structural data generation.
*   **Testing Integration:** Features components dedicated to testing flow logic, settings paths, and command handlers.

## Setup Instructions

### Prerequisites

Ensure you have the following installed on your system:
*   Node.js (LTS recommended)
*   Terraform

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/stevadora-harrison3/flowscape-builder.git
    cd flowscape-builder
    ```

2.  **Install Dependencies:**
    Navigate to the `src` directory (or check package.json if present) and install required Node dependencies.
    *(Note: Specific dependency installation details for this framework depend on actual package manifests, typically:)*
    ```bash
    npm install
    # or yarn install / pnpm install, depending on your package manager setup
    ```

3.  **Initialize Infrastructure (If deploying resources):**
    The framework includes Terraform definitions for infrastructure management.
    ```bash
    cd infrastructure
    terraform init
    terraform plan
    ```

## Usage

The framework provides modules and components that can be utilized for defining and executing flows:

*   **Flow Implementation:** Developers interact with modules like `dxf_geometry_builder.ts` and various context handlers to map logic to geometric outputs and service agents.
*   **UI Management:** Frontend components allow configuration and configuration viewing (e.g., `src/toolbar.tsx`, `src/settings_flow_test.ts`).
*   **Agent Control:** The architecture supports defining and executing background services via classes like `background_agent_execution_service.ts`.

All functional areas are connected via configuration files like `terraform_config.tf` and the core logic in the `src` directory.