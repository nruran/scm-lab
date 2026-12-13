# Session 2 Reflection

### Q1. How do Issues and pull requests together support change control?

GitHub Issues provide a record of requested changes and explain why the changes are needed. Pull requests provide a controlled way to propose and review those changes before merging them into the main branch. Linking a pull request to an Issue makes it easier to trace the reason behind each change. This process helps maintain accountability and keeps the development history organised.

### Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The merge conflict happened because two branches modified the same line of a file with different values. Git could not automatically decide which change was correct. A team can reduce conflicts by communicating regularly, pulling the latest changes before starting work and avoiding simultaneous modifications to the same files. Developers should also resolve conflicts carefully before merging.

### Q3. What would be lost if people merged straight into main without a pull request?

Merging directly into main would remove the opportunity for other developers to review the changes before they become part of the main project. Mistakes, bugs and unnecessary changes could be introduced without being noticed. The team would also lose an organised discussion and feedback record associated with the change. This could make software maintenance and accountability more difficult.