<div align="center">

# ⚙️ Windchill API

### Practical Windchill API examples for learning, customization, and day-to-day development

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![PTC Windchill](https://img.shields.io/badge/PTC%20Windchill-005F9E?style=for-the-badge)
![Eclipse](https://img.shields.io/badge/Eclipse-2C2255?style=for-the-badge&logo=eclipseide&logoColor=white)
![License](https://img.shields.io/badge/License-Learning%20Project-green?style=for-the-badge)

</div>

---

## 📌 About This Repository

**WindchillAPIs** is a learning-focused Java project from **ThePLMGuy** containing practical examples for working with **PTC Windchill APIs**.

This repository is created for developers who want to understand Windchill customization concepts such as:

- WTPart operations
- WTDocument operations
- EPMDocument / CAD document handling
- Folder and container APIs
- QuerySpec examples
- Lifecycle and workflow utilities
- Windchill server-side Java customization

---

## 🧭 Project Structure

```text
WindchillAPIs/
│
├── src/
│   └── com/
│       └── theplmguy/
│           └── wc/
│               └── Windchill API examples
│
├── .classpath
├── .project
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/iamBkash/WindchillAPIs.git
```

### 2️⃣ Import into Eclipse

```text
Eclipse → File → Import → Existing Projects into Workspace
```

Select the cloned folder:

```text
WindchillAPIs
```

### 3️⃣ Configure Windchill Libraries

Add required Windchill JARs from your Windchill installation, usually from:

```text
<WT_HOME>/codebase/WEB-INF/lib
<WT_HOME>/lib
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Windchill server-side customization |
| PTC Windchill | PLM platform |
| Eclipse IDE | Development environment |
| GitHub | Source code hosting |
| Git | Version control |

---

## 📚 Example Topics Planned

```mermaid
mindmap
  root((Windchill APIs))
    WTPart
      Create Part
      Search Part
      Version Info
      BOM Structure
    WTDocument
      Create Document
      Attach Content
      Search Document
    EPMDocument
      CAD Document
      Drawing
      Owner Link
    QuerySpec
      Search Objects
      Conditions
      Joins
    Workflow
      Tasks
      Process Info
    Utilities
      Containers
      Folders
      Lifecycle
```

---

## 🧩 Common Windchill API Areas

| Area | Description |
|---|---|
| `WTPart` | Manage parts and product structures |
| `WTDocument` | Work with documents and attachments |
| `EPMDocument` | Work with CAD documents |
| `QuerySpec` | Search Windchill objects programmatically |
| `PersistenceHelper` | Save, update, and retrieve objects |
| `FolderHelper` | Manage folder locations |
| `ContainerHelper` | Work with products, libraries, and organizations |
| `LifeCycleHelper` | Read or update lifecycle states |

---

## ⚠️ Important Notes

This project is intended for **learning and practice**.

Before running any code:

- Test first on a **DEV / TEST Windchill server**
- Do not run unverified code directly on production
- Avoid committing server-specific files
- Do not commit passwords, `wt.properties`, or proprietary customer data

---

## 👨‍💻 Author

**ThePLMGuy**

- GitHub: [ThePLMGuy](https://www.github.com/ThePLMGuy)
- LinkedIn: [ThePLMGuy](https://www.linkedin.com/company/the-plm-guy/)

---

## ⭐ Support

If this repository helps you learn Windchill customization, consider giving it a ⭐ on GitHub.

<div align="center">

### Made for Windchill learners and PLM developers 🚀
---
<details>
<summary><b>Legal Disclaimer</b></summary>

<br>

<small>
This repository is an independent educational and learning project and is not affiliated with, endorsed by, sponsored by, or supported by PTC Inc.
<br><br>
PTC, Windchill, and related product names are trademarks or registered trademarks of PTC Inc. and are used solely for identification and educational purposes.
<br><br>
No proprietary PTC source code, confidential information, licensed software components, or customer-specific intellectual property are intentionally included.
<br><br>
Users are responsible for ensuring compliance with their organization’s policies, software license agreements, and applicable laws before using any code or technique presented here.
<br><br>
If any content is found to infringe intellectual property rights or violate licensing terms, please contact the repository owner, and the content will be reviewed and removed promptly.
</small>

</details>
</div>
