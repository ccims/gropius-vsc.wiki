# Old Gropius VS Code Extension Explained

## 🎥 Video Explanation

For an in-depth explanation, watch the following video:  
[Old Gropius VS Code Extension](https://www.youtube.com/watch?v=kjnm0_lg180&list=PLtjoLZWOUD03560O9-_MLckqUmtw8Anox&index=2&ab_channel=SandroSpeth)

## 🛠 Example Use Case: Webshop Application

- Built as **microservices**.
- **Order Service** consumes the interface of the **Shipping Service**.
- A bug in the **Shipping Service's interface** propagates to the **Order Service** due to its dependency.
- Developer teams may use different **issue management systems** (e.g., GitHub, Jira).
- **Problem**: Cross-component dependency links between issues **cannot be represented semantically**.

## 🔗 Gropius Overview

- **Cross-component issue management system**.
- Acts as a **wrapper** over common issue management systems.
- Allows developers to manage cross-component issues in a **graphical way**.
- **Automatically propagates** changes to the underlying issue management systems.

## 🖥️ Gropius VS Code Extension

### ❌ Problem with Web UI
- Developers frequently switch between **Gropius Web UI** and their **IDE**.
- These context switches are **time-consuming, error-prone, and decrease productivity**.

### ✅ Solution: VS Code Extension
- Allows developers to **manage cross-component issues directly in their IDE** (e.g., VS Code).
- Provides a **focused component-specific view** of cross-component issues.
- **Preserves** all cross-component issue management features (e.g., linking to issues from other components).
- **Reduces context switches**, making issue management **faster, more accurate, and increasing productivity**.

---

## ⚙️ VS Code Extension Functionality

### 🔑 Authentication
- Developers **log into Gropius** and select existing projects, components, and issues.

### 📂 Views in the Extension
When selecting a component, the following views are opened:

1. **Component Detail View**
   - Displays **title**, **description**, and **filter functionalities**.
   - Filters available:
     - **Unclassified issues**
     - **Bug reports**
     - **Feature requests**
     - **Open / Closed issues**
     - **Issues assigned to yourself**
     - **Issues included in an opened artifact**
     - **Search box filtering by issue title and body**

2. **Issue List View**
   - Displays **all issues affecting the component**.
   - Clicking an issue opens the **Issue Detail View**.

3. **Issue Detail View**
   - Displays:
     - **Title**
     - **Body**
     - **Type**
     - **Edit options**
     - **Open / Close issue**
     - **Add / Remove labels**
     - **Linked issues**
     - **Assignees**
     - **Artifacts (files or URLs)**
   - **Issue Icons**:
     - **Type**: Unclassified, Bug Report, Feature Request.
     - **Assignment**: Whether the issue is assigned to you.
     - **Links**: Shows incoming/outgoing issue links.
   - **Additional Features**:
     - Search filtering based on **title** and **body**.
     - Link issues across components (shows component name when linking externally).
     - **File-based artifacts**:
       - Clicking a file artifact highlights the affected area.
       - Issues can be bookmarked in the sidebar.

### 🏷️ Commands
- Provides **commands for creating new issues**.

---

## 📌 Summary

The **Gropius VS Code extension** provides a **focused, component-specific** issue management system while preserving **cross-component linking** features from Gropius.

---

## ⚠️ Problems with the Extension

- The **VS Code extension is outdated** and does not support the **new Gropius metamodel**.
- **Technologically obsolete**.

---

## 🚀 How to Run?

1. **Deploy the old Gropius system**:  
   [Old Gropius Backend](https://github.com/ccims/ccims-backend-gql)

2. **Install Node.js 16 or downgrade using `nvm`**:  
   [Guide for downgrading Node.js](https://phoenixnap.com/kb/downgrade-node-version-windows)

3. **Deploy the old VS Code Extension**:  
   [Old Gropius VS Code Extension](https://github.com/ccims/ccims-vsc)
