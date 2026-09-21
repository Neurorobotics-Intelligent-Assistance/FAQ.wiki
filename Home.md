# 📚 Lab Knowledge Base & Troubleshooting Wiki

Welcome to the official technical troubleshooting portal for our laboratory. 

Please document recurring bugs and their verified fixes whenever you solve them. Sharing your solutions saves everyone valuable research time!

> **⚠️ Public Space Notice:**  
> This Wiki is publicly accessible. Never publish API keys, passwords, internal IP addresses, or unreleased research data/paper drafts here.

---

## 📌 Rules for Adding Solutions

To keep documentation readable and consistent without complex formatting, use standard Markdown:

1. **Update the Sidebar First:** Open the `Sidebar` page by clicking on the pencil symbol and add your new page name inside double square brackets under the correct category (e.g., `[[New Device]]`). Save the sidebar. There:

<img width="309" height="126" alt="image" src="https://github.com/user-attachments/assets/5a24d928-4507-412a-97c1-c79d526d1a34" />


2. **Create the Page:** Once it appears in the sidebar as a link, click on it. GitHub will instantly prompt you to create the new page.
3. **Use the Standard Template:** Populate the new page using the simple template below.

---
### Standard Page Template
When adding an entry to any page, copy and fill out this simple template:

```markdown
### Short Issue Title or Error Name

* **Environment:** (e.g., Simulink, Python, Matlab)
* **Symptom:** What happened or the exact error message from the terminal.
* **Root Cause:** Brief explanation of why the failure occurred.
* **Solution:**
  1. Step-by-step instructions or terminal commands to resolve it.
  2. Verified parameter values or code adjustments.
  3. etc...
```

___


4. **Creating or populating a new page containing multiple issues**: wrap each entry inside a collapsible dropdown so the page stays organized. Copy and paste this structure directly into the new page:

### Standard Multiple Issue page Template

```markdown
<details>
<summary><b>Issue 1: Short Error Name</b></summary>
...fill here with the description 
</details>
```