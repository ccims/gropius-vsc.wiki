This is the user documentation of the Gropius Visual Studio Code extension.
## Idea Behind The Gropius Extension

In short, **Gropius** is a cross-component issue management system. It has been created to address the challenges of managing issues across interconnected components in modern software architectures, particularly microservices and component-based systems. Traditional issue management systems (IMSs) focus primarily on single-component problems and lack awareness of the architectural dependencies that can cause issues to propagate across different parts of a system. Gropius aims to fill this gap by providing a system capable of handling cross-component issues, enabling better traceability, communication, and resolution in complex software landscapes.

The concept behind Gropius has been explained in detail in this [paper](https://link.springer.com/chapter/10.1007/978-3-031-33976-9_1), and its respective Git repository can be found [here](https://github.com/ccims/gropius).

As for the **Gropius Visual Studio Code extension**, it has been created in order to seamlessly integrate cross-component issue management into the developer workflow by bringing Gropius functionalities directly into Visual Studio Code. Because of this reason, the extension literally extends the Gropius application, thus introducing the already existing Gropius functionality inside a well-known IDE. Simply said, the goal is to aid developers by removing the need of constantly switching between coding environment and browser.

## Functionality

As already stated, the aim of the extension is to bring the functionality already available in the browser application into Visual Studio Code. In this section, we go through all the parts that make up the VS Code extension. For each view and its individual functionality blocks, we explain their purpose, how they are implemented in the browser application, and what their respective counterpart looks like in the extension. We describe each usage scenario in detail and include images to make the explanations more intuitive and easier to understand.

The extension consists of the following views — a workspace view, component versions view, component issues view, issue details view and project graphs.

### 1. Workspace View

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/7ff77750-22da-40b5-b6f3-57a3b235152a" />

![image](https://github.com/user-attachments/assets/7c95b6b5-9494-4c92-8db8-748706777da4)

![image](https://github.com/user-attachments/assets/a4075572-276a-4c67-a434-f1f298ebbef8)

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/b84302a2-e362-4391-a831-eca25f09c65f" />

### 2. Component Versions View

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/4776fcc4-e4c8-43aa-ae40-4985d88e3d0e" />

### 3. Component Issues View

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/dbcfdc7d-03bd-4b86-a3b1-2598354434de" />

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/a3233f73-82c6-4a71-8f8e-55576992d7b8" />

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/c96537ea-91a7-4b70-b752-7816fb62d0a9" />

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/91fc82f6-14c3-433e-b226-df2165fba21a" />

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/7fcf5a8e-536b-4764-902a-ec9fa35a4158" />

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/9b612407-853e-4f14-af53-010e24be8cfa" />

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/81d4ea50-99c5-4d72-a4f2-21c4f33850bd" />



### 4. Issue Details View

### 5. Project Graphs

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/806e8edd-9631-438d-aeca-48f6c3910cf8" />

