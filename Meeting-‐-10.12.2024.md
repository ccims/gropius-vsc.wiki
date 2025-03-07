# 📝 Meeting - 10.12.2024

## 📅 Date & Time
- **Date:** 10.12.2024
- **Time:** [HH:MM] (Time Zone)
- **Location:** [Meeting Platform / Room]
- **Attendees:** [List of Participants]

---

## 📌 Agenda
1. **Template Handling**
   - Clone the **Template Importer**.
   - Open the repository in **VS Code** or **Terminal**.
   - Run `npm i` and then `npm run build`.
   - Place the **JSON file** in the required directory.
   - Open **Gropius**.
   - Navigate to **Start Page → Admin → OAuth2 → +(New)**.
     - Select **Local**.
     - Set **Client… System-Admin**.
     - Check all permission boxes.
   - Run `npm start`, enter the **path to template.json** and **Client ID** from Gropius, then press the **Key Button Symbol-Code**.

2. **Testing**
   - Use **Localhost:4200/graphql**.
   - Ensure the **Token** of a user is utilized.

3. **Permissions**
   - Discuss requirements if working with a **deployed version of Gropius**.

4. **Configuration File**
   - Define which **Gropius instance** should be used.

---

## ❓ Questions & Discussion Points
- Are additional configurations needed for **OAuth2** setup?
- How to handle **permissions** when working with deployed Gropius?
- How should the **config file** be structured to ensure flexibility?

---

## 🔗 Relevant Links & Resources
- **[Gropius Documentation](https://ccims.github.io/gropius-docs/)**  
- **[Localhost GraphQL Testing](http://localhost:4200/graphql)**  

---

## ✅ Action Items & Next Steps
- **[Task 1]**: Verify OAuth2 **client permissions** – [Assigned To] – [Due Date]
- **[Task 2]**: Ensure **config file** points to the correct Gropius instance – [Assigned To] – [Due Date]
- **[Follow-ups for next meeting]**: Validate **template importing** and **token-based testing**.

---

**Notes:**  
- OAuth2 client configuration should be **documented** for future reference.  
- Ensure the **correct token** is used when testing GraphQL queries.  

---

### 🏁 Next Meeting
- **Planned Date:** [DD.MM.YYYY]
- **Topics to Cover:** Review of OAuth2 configuration & further deployment considerations.
