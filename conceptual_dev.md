# Overview for Developers

## Dispatch as a System

Traditional hospital call lights are rudimentary communication systems that typically rely on a button, switch, or pull cord to alert staff of a patient needing help. As an example, a patient might use a call light to request restroom assistance or pain medication.

These systems are poor in informing nurses and staff what the patient's request is actually for; Dispatch supplements those systems with a more detailed software-and-hardware workflow. iPads are installed at each nurse station and patient room, and Dispatch's proprietary applications on those devices communicate with each other at a much finer level of detail than traditional call lights.

Dispatch includes two applications across three repositories:

- The **Patient App**, built in React Native for patient-room devices.
- The **Staff App**, built in React Native for both Hub iPads and nurse phones.
- A **Ruby on Rails backend** repository that handles internal alerts, smoke tests, data storage, and the API that is used by frontend applications.

For a high-level explanation of product behavior, see [Overview for Healthcare Workers](conceptual_healthcare.md#overview-for-healthcare-workers). Exploring the repositories will also help provide a fuller picture. For a stack overview and implementation details, review [Core Tools](reference_dev.md#core-tools).

Stored backend data is primarily JSON and holds information on organizations, room details, care providers, devices, calls, and related configuration. For a high-level view of these relationships, see [Data Model and Backend Entities](reference_dev.md#data-model-and-backend-entities-reference).

## Deployment and Testing

Dispatch releases client-end updates through Expo in two ways:

- **OTA updates**, which can be deployed "over the air" through network without additional approval.
- **Binary releases**, which require new builds and Apple approval.

This document will not review exact requirements for differentiation between OTA and Binary releases. While most minor updates can be deployed OTA without additional declarations to Apple, any significant alteration to either app's behavoir or any changes to native code must release with a new binary. Regardless of deployment type, both should be well-reviewed and tested before mering or deployment.

Before changes are merged, developers validate their work based on the repository they modified. Backend changes are typically validated with the RSpec test suite and Rails-based checks. Frontend changes are validated in a simulator so developers can view and interact with the updated app. After opening a PR, developers also wait for AI review and then request human review before merging into `main`. Testing and release work heavily depend on the surrounding tooling and review process. For practical setup and workflow instructions, see [Testing](tasks_dev.md#testing).
