This is the user documentation of the Gropius Visual Studio Code extension.
## Idea Behind The Gropius Extension

In short, **Gropius** is a cross-component issue management system. It has been created to address the challenges of managing issues across interconnected components in modern software architectures, particularly microservices and component-based systems. Traditional issue management systems (IMSs) focus primarily on single-component problems and lack awareness of the architectural dependencies that can cause issues to propagate across different parts of a system. Gropius aims to fill this gap by providing a system capable of handling cross-component issues, enabling better traceability, communication, and resolution in complex software landscapes.

The concept behind Gropius has been explained in detail in this [paper](https://link.springer.com/chapter/10.1007/978-3-031-33976-9_1), and its respective Git repository can be found [here](https://github.com/ccims/gropius).

As for the **Gropius Visual Studio Code extension**, it has been created in order to seamlessly integrate cross-component issue management into the developer workflow by bringing Gropius functionalities directly into Visual Studio Code. Because of this reason, the extension literally extends the Gropius application, thus introducing the already existing Gropius functionality inside a well-known IDE. Simply said, the goal is to aid developers by removing the need of constantly switching between coding environment and browser.

## Functionality