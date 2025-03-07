# Workspaces in Visual Studio Code
* Sammlung von Projekten und Einstellungen
    * Bestehen aus
    * Entweder einzelner Ordner
    * Oder mehreren Ordnern
* Organisation von mehreren unabhängigen Projekten in VS-Code durch multi-root Workspaces
* Nutzung und Zugriff
    * API: vscode.workspace

![image](https://github.com/user-attachments/assets/9cac7449-a74c-497e-95cb-7b64f0c32fdd)  

`
import * as vscode from 'vscode';

export function activate(context: vscode.ExtensionContext) {
    const workspaceFolders = vscode.workspace.workspaceFolders;

    if(workspaceFolders) {
        console.log(workspaceFolders.map(f => f.uri.fsPath));
    } else {
        ...
    }
` 
*	Webview UI Toolkit
    * Verwendung von Workspaces geht nicht direkt
    * Einen direkten Zugriff auf die VS Code API
    * Abruf von vscode.worksspace.workspaceFolder
    * Mittels postMessage
## Konfigurationsdatei für Workspaces:
*.code-workspace
* Json
* Beispiel:  
 `
{
    "folders": [
        { "path": "project1" },
        { "path": "project2" }
    ],
    "settings": {
        "editor.tabSize": ",
        "files.exclude": {
            "**/.git": true,
            "**/node_modules": true
        }
    }
}
`
![image](https://github.com/user-attachments/assets/1e318e12-5b62-4704-950a-d4cd8e21190d)

* folders: Ordner für Workspace
* settings: Einstellungen für Workspace -> überschreibt settings.json
* Mehrere Ordner auf einmal öffnen: Datei -> Ordner öffnen oder Drag & Drop
    * Dann Arbeitsbereich/Workspace speichern unter
    * Speichern der Datei -> .code-workspace ist erstellt
## Erstellen von .code-workspace in Extension
![image](https://github.com/user-attachments/assets/04a69728-e572-4647-a8bd-a04d34ceb724)
* Holt den aktuellen Workspace-Ordner
* Erstellt die Datei
* Speichert aktuelle Ordner und die Einstellungen
### Wichtige Links:
https://code.visualstudio.com/docs/editor/workspaces/workspaces
https://code.visualstudio.com/docs/editor/workspaces/multi-root-workspaces

Example-Extension which uses workspaces: 
https://marketplace.visualstudio.com/items?itemName=go2sh.cmake-integration-vscode
### Beschreibung aus Proposal:
_Bei der Verwaltung komponentenübergreifender Probleme ist die Verwendung von (Multi-Root-)Workspaces in VS-Code unerlässlich. Innerhalb eines Workspace können mehrere Repositories hinzugefügt werden, was ein umfassendes komponentenübergreifendes Issue Management ermöglicht. Da die Erweiterung Komponenten (oder Komponentenversionen) nicht automatisch bestimmten Repositories zuordnen kann, wird dieses Mapping manuell über eine Workspace-Konfigurationsdatei konfiguriert._
_In Szenarien, in denen eine Komponente und ein sie betreffender Issue ausgewählt werden, können die zugehörigen Artefakte auch für andere verwandte Komponenten relevant sein. Um die Navigation und Orientierung zu verbessern, wird die Erweiterung die Möglichkeit bieten, auf verschiedene Abschnitte eines Artefakts zu klicken. Auf diese Weise können die Benutzer direkt zu der entsprechenden Codestelle innerhalb der entsprechenden Komponente springen. Darüber hinaus wird der betroffene Bereich hervorgehoben, wobei Start- und Endmarkierungen in der Haltepunktleiste angezeigt werden, was für Klarheit und verbessert die Effizienz des Arbeitsablaufs._

# Use Cases
## Multi-projects management
* Using multiple repositories and projects (indepent) in gropius
* Managing of multiple repositories

## Settings for each workspace
* Individual settings
* No need to configure the global settings.json
* Has no global impact

## Managing of files and directories
* Configuration and managing of files and directories for the workspace 

## Usage with webview
* Using information of workspace
   * List all given projects
* Show issues depentend on workspace
* 
