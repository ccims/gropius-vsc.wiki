## 🎯 Wanted Functionality

For reference, check the **[OLD Gropius VS Code Extension](https://www.notion.so/OLD-Gropius-VS-Code-Extension-1353d0037e958027b170d19dd4762123?pvs=21)**.

### 🔑 Authentication
- Users log into **Gropius** to select **existing projects, components, and issues**.

### 📂 Views in the Extension
When selecting a component, three primary views open:

#### 1️⃣ Component Detail View
- Displays **title**, **description**, and **filter functionalities**.
- Filters include:
  - **Unclassified issues**
  - **Bug reports**
  - **Feature requests**
  - **Open / Closed issues**
  - **Issues assigned to you**
  - **Issues included in an opened artifact**
  - **Search box** (filters issues by title and body)

#### 2️⃣ Issue List View
- Lists **all issues affecting the component**.
- Clicking on an issue opens the **Issue Detail View**.

#### 3️⃣ Issue Detail View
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
  - **Assignment**: Indicates if the issue is assigned to you.
  - **Links**: Shows incoming/outgoing issue links.
- **Additional Features**:
  - **Search Filtering**: Uses issue **title and body**.
  - **Linking Issues**: Additional linked issues can be added.
    - If an issue belongs to another component, its **component name** is displayed.
  - **Artifacts**:
    - Clicking a **file artifact** highlights the affected area.
    - Issue bookmarks can be added to the **sidebar of the file**.
  - **Related Issues List**: Displays issues that are **connected** to the current issue.
  - **Related Components List**: Lists **components affected by the issue** and **components affected by related issues**.
  - **Show Graph Functionality**:
    - **Visualizes related components**.
    - **Scope of the graph needs to be determined**.

---

## 🌐 Web View-Based Extension

- The extension will use **VS Code WebViews** for UI rendering.
- **Reference:** [VS Code WebView UI Toolkit](https://github.com/microsoft/vscode-webview-ui-toolkit).

---

This document outlines the functionality and structure of the **new** Gropius VS Code Extension. Let me know if anything needs adjustments! 🚀
