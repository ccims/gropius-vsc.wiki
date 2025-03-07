## 📅 Date & Time
- **Date:** 08.01.2025
- **Time:** [HH:MM] (Time Zone)
- **Location:** [Meeting Platform / Room]
- **Attendees:** [List of Participants]

---

## 📚 Pre-read

- **Docs**:  
  Add relevant documents here...

- **Team updates & gut checks**:  
  Add team member updates and gut checks here...

---

## 📌 Agenda Items

### 🔹 Questions & Answers
- **How can the old VS Code version be used?**
  - Starting the old version shows an issue with **Node.js being too new**.
  - Even after fixing the Node.js version, additional issues persist.

- **VS Code & Gropius Authentication**
  - All projects should be visible once logged in.
  - The extension should **sync continuously**.

- **Workspace Handling**
  - Consider **adding an extra view** at the bottom.
  - Determine **how to link workspaces efficiently**.
  - Components should only be **loaded when accessed** (e.g., clicking an artifact).

- **GitHub Sync**
  - **Niklas must activate** GitHub sync before usage.
  - **Code sync is not our responsibility**.
  - **Repo URLs are decorative for now**.
  - **Issues should sync** to the **Web UI**.

- **Configuration File**
  - The **Web UI does not currently support config files**.
  - **Two Web UI versions** must be distinguished.

- **Component vs. Component Version**
  - Components should be **renamed** to **ComponentVersion**.

- **Issue Management**
  - Issues are **only tied to a project**.
  - Issues **can exist outside of a project**:
    - **Project-based Issues** are **not included**.
    - **Component-based Issues** **are included**.
  - **New distinction required:**  
    - **Issues** (Project-related).  
    - **Component Issues** (Component-related, can be cross-component).

- **Pinned Issues**
  - Ask **Niklas** for clarification.

- **Key Features for the VS Code Extension**
  - **Components** should be **read-only** (new ones cannot be created or edited in the extension).
  - **Issues** should be **created and edited** within the extension.

- **Expand Button**
  - The button should **open a tab** providing a **broader overview** of **issues and components**.

- **Next Meeting**: 📅 **22.01.2025 at 11:00 AM**

---

## ❓ Questions & Discussion Points
- How should we **separate** standard issues from **component issues**?
- How can we **handle component versions** properly in the extension?
- Should we integrate **config file management in a future Web UI update**?

---

## 🔗 Relevant Links & Resources
- **[Gropius Documentation](https://ccims.github.io/gropius-docs/)**  

---

## ✅ Action Items & Next Steps

| **Task** | **Assigned To** | **Due Date** |
|---------|---------------|------------|
| **Discuss Pinned Issues with Niklas** | [Assigned To] | [Due Date] |
| **Determine how to separate Issues & Component Issues** | [Assigned To] | [Due Date] |
| **Decide how to manage Component Versions** | [Assigned To] | [Due Date] |
| **Plan Expand Button Implementation** | [Assigned To] | [Due Date] |

---

**Notes:**  
- Clarify how **Web UI versions impact our extension**.  
- Ensure that **workspaces only load components when necessary**.  

---

### 🏁 Next Meeting
- **Planned Date:** 22.01.2025
- **Topics to Cover:** **Component Versions, Issue Management, and Workspace Handling**.
