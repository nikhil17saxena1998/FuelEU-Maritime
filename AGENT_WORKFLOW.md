## AI Agent Workflow Log
## AI Tools Used

- ChatGPT – used for planning the system architecture, creating initial project structure ideas, and helping with documentation.

- GitHub Copilot – used during coding to complete repetitive TypeScript code and speed up development.

## Development Process

Most of the project was developed manually based on the assignment requirements.
AI tools were only used occasionally to help with debugging, confirming design decisions, and generating small helper code snippets.

The development followed these main steps:

Planned the project structure using a hexagonal architecture approach.

Created the PostgreSQL database schema for routes, compliance balances, and pooling.

Implemented backend services and REST APIs using Node.js and TypeScript.

Built a React dashboard with separate sections for routes, comparisons, banking, and pooling.

Connected the frontend components to the backend APIs.

Used AI tools only when needed for troubleshooting or small improvements.

## Example Interactions With AI Tools
Example 1 – Architecture Guidance

## Prompt

Suggest a clean folder structure for a Node.js + TypeScript backend using hexagonal architecture.

## Outcome

The response helped confirm a structure that separates:

domain entities

application use cases

ports (repository interfaces)

adapters (controllers and database implementations)

This structure was then created manually in the project.

## Example 2 – Debugging Help

## Prompt

The baseline route update should ensure that only one route is marked as baseline. How can this be handled safely in PostgreSQL?

## Outcome

The suggestion recommended using a database transaction.
The final implementation resets the existing baseline first and then sets the new one within the same transaction.

## Example 3 – Frontend Data Flow

# Prompt

What is a good way for React components to fetch route comparison data from a backend API?

# Outcome

The response suggested creating a small API client layer with hooks to handle requests to the REST endpoints.
This pattern was used in the frontend.

# Validation and Manual Review

All AI-generated suggestions were carefully reviewed before being used.

The following checks were performed:

ensuring API routes follow the assignment requirements

verifying the baseline comparison logic and FuelEU target values

making sure only one route is marked as the baseline

validating database queries with the schema

keeping React UI components separate from domain logic

If any AI-generated code looked unclear or unnecessarily complex, it was simplified manually.

# Observations

AI tools were mainly helpful for:

fixing bugs and debugging issues

confirming architecture decisions

generating small helper code snippets

improving documentation structure

However, important domain logic such as compliance calculations and pooling behavior was implemented and verified manually.