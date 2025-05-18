## User Documentation

This is the user documentation of the Gropius Visual Studio Code extension. To begin using the extension, first configure your workspace mapping by following the instructions in the [Mapping Folders to Component Versions](#mapping-folders-to-component-versions) section, which will connect your local workspace to the Gropius components and enable all cross-component issue management features.

---
## About Gropius

**Gropius** is a cross-component issue management system, which has been created to address the challenges of managing issues across interconnected components in modern software architectures, particularly microservices and component-based systems. Traditional issue management systems (IMSs) focus primarily on single-component problems and lack awareness of the architectural dependencies that can cause issues to propagate across different parts of a system. Gropius aims to fill this gap by providing a system capable of handling cross-component issues. The concept behind Gropius has been explained in detail in this [paper](https://link.springer.com/chapter/10.1007/978-3-031-33976-9_1), and its respective Git repository can be found [here](https://github.com/ccims/gropius).

## The Gropius Extension

The **Gropius Visual Studio Code extension** has been created in order to seamlessly integrate cross-component issue management into the developer workflow by bringing Gropius functionalities directly into Visual Studio Code. Because of this reason, the extension extends the Gropius application, thus introducing the already existing Gropius functionality inside a well-known IDE. Simply said, the goal is to aid developers by removing the need of constantly switching between coding environment and browser.

---

## Functionality

In this section, we go through all the parts that make up the VS Code extension. For each view and its individual functionality blocks, we explain their purpose and how to use them, including images to make the explanations clearer. The extension consists of the following views: component versions view, component issues view and issue details view. It also includes a workspace graph and an issue graph.

<details>
<summary>📚 Click to expand Navigation Links</summary>

- [Workspace](#1-workspace)
- [Component Versions View](#2-component-versions-view)
- [Component Issues View](#3-component-issues-view)
- [Issue Details View](#4-issue-details-view)
  - [Relevant Information](#relevant-information)
  - [Labels](#labels)
  - [Affected Entities](#affected-entities)
  - [Description](#description)
  - [Comments](#comments)
  - [Related Issues](#related-issues)
  - [Assignments](#assignments)
  - [Artifacts](#artifacts)
  - [Templated Fields](#templated-fields)
- [Workspace Graph and Issue Graph](#5-workspace-graph-and-issue-graph)

</details>

---

## 1. Workspace

Gropius targets developers working on several components (with issues propagating in-between those components) at the same time. A handy functionality of Visual Studio Code is that developers can create and work inside **workspaces**. A workspace consists of one or more root folders, e.g., each of them implementing a different component of a system. This in turn defines the most important use-case for the Gropius extension — concurrent work on different components (opened inside the same workspace) and management of the issues that propagate between those components. Here, it is important to note that not all components necessarily originate from the same project.

The first step is to define our workspace, import the projects and components that we plan to work on and then map them to the corresponding component versions.

<!-- Workspace Configuration -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/7ff77750-22da-40b5-b6f3-57a3b235152a" />

E.g., we can first add an initial folder (of a component) with which we can initiate our workspace.

<!-- Open Folder -->
![image](https://github.com/user-attachments/assets/7c95b6b5-9494-4c92-8db8-748706777da4)

Then, we can add additional folders to our workspace.

<!-- Add Folder To Workspace -->
![image](https://github.com/user-attachments/assets/a4075572-276a-4c67-a434-f1f298ebbef8)

### Mapping Folders to Component Versions
The Gropius extension requires a mapping configuration for each workspace root folder to connect your local development environment with the Gropius issue management system. This mapping establishes which folders in your workspace correspond to which component versions in Gropius.

#### Configuration Structure
For each workspace root folder, you need to create a `.gropius.yaml` configuration file at the root of that folder. This file defines how folders within that workspace root map to Gropius components and component versions. The mapping does not need to cover every folder in your workspace (partial mapping is allowed - some root folders can be unmapped). Mappings must not overlap to prevent ambiguity.

Example of a root folder structure including the `.gropius.yaml` configuration file:

![image](https://github.com/user-attachments/assets/18d1c9a1-dda7-4a92-a137-efa980850c4a)

**Two Options for Mapping Components**: You have two different ways to map your folders to component versions:

* **Option 1:** Direct Component Version Mapping: Map a folder directly to a specific component version using its component version ID. This is the most precise mapping option as it targets an exact version.

`.gropius.yaml` using direct component version mapping:

```
mappings:
  - path: "/"
    componentVersion: "component-version-id"  # ID of the specific component version
```

This maps the entire root folder to a specific component version.

You can also map specific subfolders:

```
mappings:
  - path: "/src"
    componentVersion: "component-version-id-1"  # ID of Component A Version 1.0
  - path: "/docs"
    componentVersion: "component-version-id-2"  # ID of Documentation Component Version 2.3
```

* **Option 2:** ComponentID + ProjectID Mapping: Map a folder to a component ID combined with a project ID. This automatically resolves to ALL component versions in the specified project that match the component. This is useful when you want to work with all versions of a component within a specific project.

Example `.gropius.yaml` using component + project mapping:

```
mappings:
  - path: "/frontend"
    project: "project-id"       # ID of your project
    component: "component-id"   # ID of frontend component that has multiple versions in this project
  - path: "/backend"
    project: "project-id"       # Same or different project ID
    component: "component-id"   # ID of backend component
```

If a root folder doesn't correspond to any Gropius component version, you can still create an empty mapping file:

```
mappings: [] # empty, since no component version corresponds to anything in this root folder
```

[🔝 Back to Top](#user-documentation)

---

## 2. Component Versions View

In Gropius we do not only work with components, but also with component versions. Inside the Component Versions View, we see a structure that lists all mapped folders currently opened in our workspace, the components affected by those repositories, and the component versions worked upon.

E.g., we have a component called _Order Management Service_. When we hover over it, we can see its description. We can also see that there is only one version of it affected by the corresponding folder, and that is _v2_. But since we work inside a workspace that consists of multiple root folders, we can also see the same component listed under the folder _multi-component-root_. There, the code opened affects two versions of the service, those being _v1_ and _v2_.

<!-- Component Versions -->
![image](https://github.com/user-attachments/assets/8c2163e4-2ca0-4f98-9af9-5d1d4e319158)

Gropius manages cross-component issues, so when clicking on a component or a component version, one can see all relevant issues in the following view.

[🔝 Back to Top](#user-documentation)

---

## 3. Component Issues View

In this view, all issues related to a given component or component version are listed. When selecting in the Component Versions View, your selection affects which issues are displayed:

* Clicking on a component name is the same as selecting the first version tag: all issues related to that component are shown.
* Clicking on any specific version tag also shows all component issues initially.
* To see only issues affecting a particular version, use the "V" filter button in the filter toolbar - this version filter narrows the list to show only issues that affect the specifically selected component version.

This filtering mechanism allows you to toggle between viewing all component issues and just those affecting a specific version. The search bar allows us to search for a specific issue.

<!-- Search Bar -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/a3233f73-82c6-4a71-8f8e-55576992d7b8" />

Multiple filtering options exist. One can look for issues depending on their status (e.g., Open) or their type (e.g., Bug). The issues can also be ordered alphabetically. The icon shown for each issue in the list of issues signals about the status and type, as well as whether it has incoming or outgoing relations.
<!-- Filter -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/c96537ea-91a7-4b70-b752-7816fb62d0a9" />

---

### Creating New Issues

New issues can be created as shown in the following image. In the first tab, one can define the title, template, type, and state of an issue. Required fields are indicated.

<!-- Issue Creation - Page 1 -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/91fc82f6-14c3-433e-b226-df2165fba21a" />

In the second tab, one can write the issue's description. The description can be written in **Markdown format**, allowing highlighting and structuring information more easily. There is also an option to preview how the description would look when processed.

<!-- Issue Creation - Page 2 -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/7fcf5a8e-536b-4764-902a-ec9fa35a4158" />

In the third tab, values for the templated fields can be filled in - what is to be filled in depends on the issue template. In the following example the estimated effort can be selected. 

<!-- Issue Creation - Page 3 -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/9b612407-853e-4f14-af53-010e24be8cfa" />

Having created the issue, we can now view it in the list of issues. Keep in mind that the issue is created for the component currently selected in the Component Versions View. If you have selected a version, the issue will be created for the corresponding component.
In our ongoing example, this would be the _Order Management Service_.

<!-- Issue Creation - Issue Created -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/81d4ea50-99c5-4d72-a4f2-21c4f33850bd" />

[🔝 Back to Top](#user-documentation)

---

## 4. Issue Details View

After clicking on an issue from the list of issues, we can open its respective **Issue Details View**.

<!-- Open Issue Details -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/030efe72-3b5f-45f9-aca3-acbf408bf621" />

In this view, we can see all information relevant for the given issue, but also edit it. In this example, we will look at an issue called _Load Balancing and Horizontal Scaling_.

<!-- Issue Details View -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/868bef43-cd6b-431d-9862-da2468e5e846" />

[🔝 Back to Top](#user-documentation)

---

### Relevant Information

The title of the issue can be edited.

<!-- Issue Title Editing -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/293fba44-0dc4-416e-91b8-322517dfbada" />

The relevant page of the issue can be opened in the **Gropius browser application**.

<!-- Open in Browser -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/f2ea73f5-aaee-42b2-b460-3db26015336b" />

We can edit the **type** of the issue.  

<!-- Issue Type -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/37c11d8b-802f-4cf3-8386-351415f375f4" />

We can also edit the **state** of the issue. The state is represented by a color:  
- Green for _Open_,
- Red for _Not Planned_ or _Completed_, etc.

<!-- Issue State -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/c43661df-abda-464f-8570-7f6dd2a36848" />

Additionally, we can set the **priority** of the issue. Currently, it is set to _High_.

<!-- Issue Priority -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/aafdb2cf-9bd1-40f0-a967-6fe2218ba2d1" />

[🔝 Back to Top](#user-documentation)

---

### Labels

In this section, we handle functionality related to **labels**:

You can edit and remove labels.  
Currently, _Load Balancing and Horizontal Scaling_ has the labels _pretty hard_ and _2 people needed_.

<!-- Edit Labels -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/fdd0e07f-a442-401b-be34-ad13d263c1dd" />
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/70d0654d-d6a0-43b2-bada-760feb232837" />

You can also **search for and add new labels**.

<!-- Search Labels -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/2ad1d5ff-f7cc-4bb3-bf9a-8059981d18a8" />
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/8e1ba458-466a-4a78-9cc8-41f5c28dd1a6" />
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/7604d4dd-eac8-4ab7-9655-6c587420cff0" />
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/72fd2f54-4350-46b2-b86d-ca83c778576f" />

Additionally, you can **create new labels** — set a title, description, and color.

<!-- Create New Label -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/6150f6c9-ef11-45c7-80a5-33427148dbbb" />
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/67fe4d9d-a041-4e50-abb8-5929425e8b49" />
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/b18c826a-6f7b-4fad-925f-8c017879ff3c" />
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/f9431341-564e-4b28-968a-1e9cde29e5d9" />
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/10ed04ce-7efd-44b5-96e0-25a2fbb49f53" />

[🔝 Back to Top](#user-documentation)

---

### Affected Entities

We can also see all **entities affected** by the issue. In our ongoing example, _Load Balancing and Horizontal Scaling_ affects the project _Package Delivery System_, as well as several component versions.

<!-- Affected Entities -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/1ae3971c-29a6-483e-8582-8897ca4017ef" />

Affected entities can also be removed for the issue through the extension.

<!-- Affected Entities - Remove -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/fc0f3309-24ed-4fcd-be16-cf9980f021fb" />

Furthermore, new affected entities can be added.

<!-- Affected Entities - Add New -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/36a72285-9f2f-4c74-ba08-083ed463d810" />
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/973b487a-0ee1-4f14-a022-34f748aa3450" />

[🔝 Back to Top](#user-documentation)

---

### Description

You can specify or edit the **description** of an issue.

<!-- Description View -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/3754ac4a-4766-4068-b6f7-acf041c9b136" />

When editing, the description is loaded in a larger window on the right, which allows you to use the Preview support by VSCode.

<!-- Description Edit -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/32a401d2-d707-4b05-99ef-29cde7ab7891" />

<!-- Description Preview -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/1aa53b72-efe7-4008-a025-ca34c02ac3d2" />

[🔝 Back to Top](#user-documentation)

---

### Comments

You can view all **comments** related to the issue - date of creation and user are also displayed. A comment can be edited and deleted and new comments can be created similarly to the way the description can be edited.

<!-- Comments -->
![image](https://github.com/user-attachments/assets/ba3b3067-dcd0-48f3-9390-99afba749094)

[🔝 Back to Top](#user-documentation)

---

### Related Issues

One can view and edit all **related issues**: An issue can have **outgoing relations** (defined here) and **incoming relations** (defined by other issues).

<!-- Related Issues -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/b6ab4994-4d46-46af-a0a6-7210ef238dc0" />

Editing outgoing relations is possible — including changing relation types or removing/adding relations:

<!-- Edit Outgoing Relations -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/89297407-4620-4b8d-9ccc-4f316c58943f" />
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/349ce9ed-8ab8-4972-b78d-cb1c7dabe4af" />

Adding new outgoing relations:

<!-- Add Outgoing Relations -->
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/5b354142-e952-4973-9d1a-9ce23a2930dd" />
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/ab390491-9ad1-4cd8-bcbe-01b0739e8422" />

[🔝 Back to Top](#user-documentation)

---

### Assignments

You can view **who is assigned** to the issue. New assignments can be created, current assignments can be deleted. You can search for users in a search field and you can change the type of assignment. The list of types in the dropdown depends on the assignment template.

<!-- Assignments -->
![image](https://github.com/user-attachments/assets/3e88e2c8-4d5d-423a-a562-f9f4cf849110)


[🔝 Back to Top](#user-documentation)

---

### Artifacts

Artifacts in Gropius are segments of code that are affected by or related to issues. A single piece of code can be associated with multiple issues, providing traceability between code and the issues that affect it.

**Visual Indicators**
* Open issues' artifacts are always highlighted with an icon in the editor, regardless of whether the issue is currently selected in the extension
* For issues in other states (e.g., completed, closed), artifacts are only highlighted when the corresponding issue is opened in the Issue Details view
* The highlighting is done using the issue icon for the first and the last line of the code block. If a line is highlighted more than once, a number appears next to it indicating the number of relevant artifacts.

![image](https://github.com/user-attachments/assets/3ba61806-466c-4698-906c-b239c7e7edb8)

**Viewing Issue Details from Artifacts**

To quickly view an issue associated with a code artifact, right-click on any line that has an artifact indicator (gutter icon) and select "View Associated Issues" from the context menu. This will open the issue in the Issue Details view. 

![image](https://github.com/user-attachments/assets/df93da25-2898-4d6d-b878-13bdea9bde21)

If multiple issues are associated with the same line of code, a selection menu will appear allowing you to choose which issue to view.

![image](https://github.com/user-attachments/assets/5861750f-7b9e-410a-8901-59354e8f7099)


To **create an artifact directly for the currently selected issue**:

1. Open the corresponding file in the editor
2. Select the relevant code with your mouse
3. Click the "Create" button in the issue's Artifact section
4. You'll be prompted to select:
* The trackable entity (project or component) that the artifact is related to
* The artifact template
* Optionally, to write a description for the artifact

**Note:** If you're not prompted for one of these options, it means there's only one possible choice available. Once everything is selected, the artifact will be created for the issue that's currently open in the Issue Details view.

![image](https://github.com/user-attachments/assets/81f3c658-e443-4707-bab3-e0008fa373c8)

You can also **create artifacts that aren't initially attached to any issue**:

1. Open the file in the editor
2. Select the relevant code with your mouse
3. Right-click and select "Create Standalone Artifact"
4. You'll be prompted for the same information as when creating artifacts for an issue

These standalone artifacts can later be added to issues as needed.

![image](https://github.com/user-attachments/assets/f88552ad-43b4-4ce0-aacd-028174ad0908)

You can **add existing artifacts** to an issue through the Issue Details view: In the Artifacts section, click the "Add" button. Only relevant artifacts will be shown in the selection list - those with trackable components that the issue affects. Relevant standalone artifacts will also appear in this list. Select the artifact(s) you want to add.

To **remove an artifact from an issue**: In the Issue Details view, find the artifact in the Artifacts section and xlick the "X" button next to the artifact. **Important: **This action only removes the association between the artifact and the issue - it **does not delete the artifact itself**. The artifact can be added again later if needed. 
To permanently delete an artifact, you must use the Gropius browser interface.

[🔝 Back to Top](#user-documentation)

---

### Templated Fields

These are customizable fields that depend on the issue template and define additional information for an issue. An example is _Estimated Effort_ - in the previous example, where an issue was created, we selected the value of the templated field _Estimated Effort_.

<!-- Examples for Templated Fields -->
![image](https://github.com/user-attachments/assets/8b0fb448-5484-4ff8-9a86-2ab287a8e807)


[🔝 Back to Top](#user-documentation)

---

## 5. Workspace Graph and Issue Graph

While in the Browser UI we have a graph for a project, the extension allows visualizing a graph for a workspace and a graph for an issue and using **interactive graphs**. 

**Workspace Graph:** displays all Gropius component versions that exist within your VSCode workspace. The workspace graph can be accessed via a button in the Component Versions View, allowing you to visualize the architectural landscape of your entire workspace at once.

![image](https://github.com/user-attachments/assets/9e68532d-b636-4572-adfb-e9356ce06f87)

**Issue Graph:** shows the relationships between the current issue and other connected entities in the Gropius system. The issue graph can be accessed through a button in the Issue Details View.

![image](https://github.com/user-attachments/assets/c1b78402-9d57-4d13-ae92-0e155be04f91)

Both graphs offer interactive functionality, allowing you to explore relationships, zoom in and out, and better understand the connections within your system.

[🔝 Back to Top](#user-documentation)

---

## Thank You!

Thank you for using the **Gropius Visual Studio Code Extension**! 🚀 We hope this tool helps make your cross-component issue management easier, faster, and more efficient. For feedback, questions, or contributions, feel free to reach out via [Gropius GitHub](https://github.com/ccims) or open an issue in the [extension repository](https://github.com/ccims/gropius-vsc).

Happy coding! 👩‍💻👨‍💻
