## 📅 Date & Time
- **Date:** 06.11.2024
- **Time:** [HH:MM] (Time Zone)
- **Location:** [Meeting Platform / Room]
- **Attendees:** [List of Participants]

---

## 📌 Agenda
1. **Gropius Introduction**
   - No need for a detailed introduction, as most attendees are already familiar with it.

2. **VS Code Workspaces for Gropius Components**
   - Utilize **VS Code Workspaces** to display **Gropius components**.

3. **Artifacts**
   - Discussion on how **artifacts** should be handled within the extension.

4. **VS Code Extensions & Features**
   - Managing **Files** and **Editors**.
   - Using **GitHub Issue Notebooks**:
     - [GitHub Issue Notebooks Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-github-issue-notebooks)
   - Implementing **TreeViews** for hierarchical component management.

---

## ❓ Questions & Discussion Points

### 🔹 Notes from Kristina:

#### **Slide Changes**
- Remove the **Gropius overview slide** (everyone is already familiar with it).
- Add a slide explaining the **new Gropius version based on a new metamodel**, clarifying that the **old extension no longer works**.
- Abstractly introduce the **new metamodel and the need for a new extension** in the motivation slide.

#### **Open Question: Should We Use VS Code Workspaces?**
**Explanation:**
- VS Code Workspaces could help **map repositories to Gropius components**.
- If a **monorepo** (e.g., GitHub Bypass) contains multiple components, the extension should automatically recognize these components.
- **Possible Implementation:**
  - A `.gropius` configuration file inside the monorepo.
  - VS Code configuration linking **directories** to **Gropius components**.
  - Automatically detecting projects/components based on file structure.

**To be discussed (not proposal-relevant):**  
- **Graph Project Context**: Should the project context be tied to specific versions?
- **Displaying components in the workspace without specific versions** might not be ideal.

---

## 🔗 Relevant Links & Resources
- **[GitHub Issue Notebooks Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-github-issue-notebooks)**
- **[VS Code GitHub Issues Integration](https://code.visualstudio.com/blogs/2020/05/06/github-issues-integration)**

---

## ✅ Action Items & Next Steps

### **General Feature Ideas**
- **Artifacts & Effects**:  
  - Clicking an issue should open related artifacts.
  - Should work across **multiple repositories in a workspace**.
  - Requires **mapping between folders and components**.

- **UI & Design Considerations**:
  - Use **VS Code native design** instead of Gropius-specific UI.
  - Authentication handled via **VS Code pop-up ("Sign in with Gropius")**.
  - Utilize **VS Code sidebar sections**:
    - One section for the **graph**.
    - Another for **components**.
    - Another for **issues**.
  - Ability to **switch between component and issue views**.

- **Sidebar vs. Dedicated Views**:
  - Prioritize **keeping everything in the sidebar**.
  - Avoid **opening a new tab for each issue**.
  - Use a **recycled tab approach** (like Markdown previews).
  - Optional: Provide a **"Open in Dedicated View"** button for detailed issue views.

- **Mockups for the Presentation**:
  - Focus on the **sidebar UI** in the slides.
  - Avoid showing the **entire screen**.
  - Remove unnecessary **Component View** discussions.

---

**Notes:**  
- Discuss how **symbolic links** could be used in **multi-root VS Code workspaces**.  
- Determine whether **component versioning** should be included in workspace configurations.  

---

### 🏁 Next Meeting
- **Planned Date:** [DD.MM.YYYY]
- **Topics to Cover:** Further refinement of **workspace handling** and **UI mockups**.
