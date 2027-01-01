# Linux File Permissions Management — Lab Notes

Concise summary of Linux commands and authorization updates performed for a research team's `projects` directory to enforce least-privilege access.

---

## Key Commands & Actions

| Task | Command Used | Rationale |
| :--- | :--- | :--- |
| **Inspect directory & hidden files** | `ls -la` | Lists detailed metadata and 10-character permission strings, including hidden files prefixed with `.`. |
| **Remove `other` write access** | `chmod o-w project_k.txt` | Policy prohibits write access for `other` on any project file. |
| **Lock down archived hidden file** | `chmod u-w,g-w,g+r .project_x.txt` | Removes write access for user and group while ensuring both retain read access to the archived file. |
| **Restrict directory access** | `chmod g-x drafts` | Removes group execute permissions so only the owner (`researcher2`) can access `drafts` and its contents. |

---

## Reading the 10-Character Permission String

Example: `-rw-rw-r--` (`project_t.txt`)

* **1st character (`-` / `d`):** File type (`-` = regular file, `d` = directory).
* **2nd–4th (`rw-`):** User (owner) permissions — read, write, no execute.
* **5th–7th (`rw-`):** Group permissions — read, write, no execute.
* **8th–10th (`r--`):** Other permissions — read only.

---

## Takeaway

Auditing permissions with `ls -la` before applying targeted `chmod` changes ensures files, hidden archives (`.project_x.txt`), and sensitive directories (`drafts`) align with least-privilege policies without unintentionally locking out authorized users.
