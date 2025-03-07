# Gropius Metamodel Explained

## 🚀 Functionality

- **Architecture Graph**: A structured representation mapping components, interfaces, and their relationships.
- Serves as an **ontological metamodel**, defining entities and their connections via **templates** (i.e., types).

### 🏗️ Templates & Structure

- **Component Templates**: Define types of components (e.g., Library, Microservice, Infrastructure Component, Database).
- **Interface Templates**: Define types of interfaces (e.g., REST API, GraphQL API).
- **Relation Templates**: Define types of relations (e.g., `hosted-on`: connects a microservice to an infrastructure component).
- **Issue Templates**: Define structured issue categories.

### 📌 Template Fields

- Templates contain **template fields** to store additional structured information.

### 🔄 Component Versions

- Components exist in different **versions**, allowing tracking of changes over time.

### 🛠️ Issue Management

Issues are defined by **types**, **states**, **relations**, and **attributes**:

- **Types**: Bug, Feature, Misc, Task (Defined by templates).
- **States**: In Progress, Under Review, Done.
- **Attributes**:
  - **Components & Projects**: Issues can be linked to specific components or projects.
  - **Labels**: Tagging system for categorization.
  - **Assignments**: Assign users to issues.
  - **Priority**: Define urgency levels.
  - **Relations**: Issues can have **typed** incoming/outgoing relations.
  - **Affects**: Issues can impact entire projects, multiple components, or specific component versions.
  - **Estimated Effort & Sprint**: Time estimation and sprint planning.

### 🔑 Authentication

- Uses **standard OAuth provider** for authentication and authorization.

