* Clone template importer: https://github.com/ccims/template-importer
* Open repository in vs-code or in a terminal
* Run:
   * npm i
   * npm run build
* Copy template.json to directory
[templates 1.json](https://github.com/user-attachments/files/18978690/templates.1.json)
* Open Gropius
   * Homepage -> Admin -> OAuth2 -> +
      * Local
      * Client ... System-Admin
      * Set all
![example_pic](https://github.com/user-attachments/assets/705005de-9274-45db-be55-56c50d22cc9e)

   * npm start
      * Add path to template.json 
      * id of the gropius client 
      * Secret-Key -> Key-Symbol

`
npm start ./template.json <id-of-client> <secret-key>
`
