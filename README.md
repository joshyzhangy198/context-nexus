# Context Nexus

A framework for synchronizing agent activities, managing system context, and orchestrating complex pipeline flows.

Context Nexus is a comprehensive framework designed to provide a cohesive environment for managing agent interactions, system configurations, and multi-step operational workflows. It serves as the central hub for synchronizing data between system contexts, invoking capabilities, handling network operations, and displaying necessary configuration and status information through an integrated user interface.

## Features

*   **Agent Synchronization:** Frameworks designed to synchronize and manage the activities of multiple agents.
*   **System Context Management:** Sophisticated management system for collecting, processing, and storing dynamic system and agent context.
*   **Pipeline Orchestration:** Tools for orchestrating complex pipeline flows by managing dependencies and transitions between activities.
*   **Capability Invocation:** A centralized system for invoking specific agent capabilities.
*   **Network Interaction:** Built-in utilities for handling network tunnels, host actions, and service utilities (e.g., Istio).
*   **System Control:** Interface for managing low-level system operations, such as managing pseudo-terminal sessions (pty) and checking agent statuses.
*   **Declarative Specification:** Defines project and framework specifications via JSON files, aiding in stable architecture.
*   **Graphical Interface Support:** Components for managing settings, input/output, file handling, system views, and status feedback, enabling complex flow visualization.
*   **Data Formatting:** Utilities for consistent timestamp management and data dedentation.

## Getting Started

### Prerequisites

*   Node.js (LTS recommended)
*   npm or yarn

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/joshyzhangy198/context-nexus.git
    cd context-nexus
    ```

2.  Install dependencies:
    ```bash
    npm install
    # or
    yarn install
    ```

### Running the Application

The implementation of context-nexus typically involves setting up the framework specifications and starting the runtime environment defined in the system architecture specification.

*Specific setup instructions for execution of pipeline flows or running demos should be detailed within the `demo` directory.*

## Architecture Overview

Context Nexus is structured around core elements responsible for context management, agent actions, network utilities, system interaction, and a unified UI layer.

### Core Modules

*   **`src/core/`**: Houses the foundational logic for pipeline flow, performance event tracking, tool kit management, and main plugin synchronization logic.
*   **`src/capability/`**: Defines the interaction layer for invoking agents and operational capabilities.
*   **`src/network/`**: Provides essential networking utilities, including tunnel management and service interaction support (e.g., Istio integration).
*   **`src/system/`**: Manages direct interaction and monitoring of underlying system processes.
*   **`src/ui/`**: Components handling user interaction, display of options, file inputs, management drawer components, and visual feedback (e.g., screenshots, toast messages).

## File Breakdown

### Core Logic & Context

*   `src/core/pipeline_context.ts`: Manages the state and context flow of active pipelines.
*   `src/core/tool_kit.ts`: Central hub for performing complex operations and orchestrating tool usage.
*   `src/core/performance_events.ts`: Tracks metrics and events critical for monitoring pipeline performance.
*   `src/core/plugin_logic.ts`: Contains the logic for synchronizing agent activities and applying plugin rules.

### Agent & Network

*   `src/agent/agent_status_checks.ts`: Logic for monitoring the real-time status of deployed agents.
*   `src/network/tunnel_host_actions.ts`: Utilities for managing host-level network tasks within the framework.
*   `src/network/istio_utils.ts`: Utilities specific to integrating with service mesh functionalities.

### System & I/O

*   `src/system/pty_manager.ts`: Module responsible for managing and monitoring pseudo-terminal sessions for system interaction.
*   `src/zalo/zalo_manage.tsx`: Specific module for managing interactions or flows related to Zalo system contexts.
*   `src/utils/timestamp_formatter.tsx`: Utility function for standardizing time formats.
*   `src/utils/dedent.ts`: Utility for consistent code formatting.

### User Interface

*   `src/ui/landing_nav.tsx`: Main navigation element for the application.
*   `src/ui/drawer_components.tsx`: Components defining the sidebar/drawer UI elements.
*   `src/ui/file-input.tsx`: Component for handling file selections.
*   `src/ui/options_index.tsx`: Interface for managing configuration options.
*   `src/ui/step_screenshot_matcher.tsx`: Functionality for matching UI steps based on screenshots, crucial for visual testing or flow verification.
*   `src/ui/toast_manager.tsx`: Manages non-blocking notification feedback for the user.

### Generative & Flow Definition

*   `src/generate/generate_ng_container_ops.ts`: Logic used for generating specific operations, such as Next Generation (NG) container operations.
*   `src/pipeline_context.ts`: Defines the data structure for managing pipeline context flows.
*   `src/demo/demo_mode_design.ts`: Designs and implements specific demonstration workflows.

## Specification

The system behavior and structure is defined by the external specification documents:

*   `specification.json`: Defines the overall framework requirements.
*   `pull_request_description.json`: Details context and requirements for PRs related to the project.
*   `src/architecture/architecture_spec.ts`: Defines the high-level structural design and layer interactions.