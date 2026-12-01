
# Session 2 Reflection

## Q1: How do Issues and Pull Requests together support change control?

Issues on GitHub enable the developers to capture and record changes which have been requested before starting the implementation process. Pull Requests give the developers an opportunity to suggest the changes and then review those changes. Linking of Issues to Pull Request allows the team to follow up on the changes right from the point where it was first requested until its completion.

## Q2: Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The reason why there was a merge conflict was that both the branches made changes to the same line of code in the conflict-demo.md file but with different deployment targets. The deployment target for Branch A was “staging” whereas for Branch B it was “production”. Hence, it became impossible for Git to decide which changes to keep and which not. In order to avoid such situations, team members should maintain communication and coordinate while working on shared files.

## Q3: What would be lost if people merged straight into main without a Pull Request?

By integrating the changes into the main branch without going through the process of a Pull Request, we will lose the chance to review the changes formally and get feedback on them before integrating them into the system. There is a greater likelihood of making errors and changes that don’t satisfy the requirements. We will also miss having an account of the discussion, reviews, and approvals done on each change made.
