### Roles

**Lead :** José Luis Terán

**DevOps :** Salet Gutierrez

**Developers:**
- Gabriela Garcia
- Salet Gutierrez
- Alex Paca
- José Luis Terán

***

### DOR

- Each US must have its unique ID.
- Each US must have its descriptive and short or summarized title.
- Each US must have its acceptance criteria.
- US must have functionality.
- Approval of the whole team.

***

### DOD

- User Stories must not have any associated bugs.
- User Stories must be approved by two reviewers.
- Each U.S. related to an endpoint should be documented by the developer working on.
- Unit tests?? **(Ask the Trainer)** TBD

***

### Workflow - Gitflow

Regarding the branch policy in the development of the project:

* **Main:** This is the main branch of the project and contains the production code. Work is never done directly on this branch, except for hotfixes **(urgent fixes)**.

* **Develop:** This is the main development branch. Work is also not done directly on it. All feature branches are created from this branch.

* **Feature:** These are branches where new features are normally developed. They are created from the develop branch. 

   *  Each feature branch should be named with the corresponding **card ID** and **title**, e.g., 

      > feature/ID-01/card-title.

* **Hotfix:** These branches are used to fix critical errors in production. They are created from the main branch and merged into both the main and develop branches to apply the hotfix in production and keep it available for future developments. 
   * For example: 
     > hotfix/ID-01/card-title.

***

### Branching Model

The main branches are:

* **Main:** Contains the production code and is merged with the development code through the Develop branch.<br>
* **Develop:** Contains pre-production code and receives feature integrations once they are completed.

During the development cycle, several types of branches are used:

* **Feature:** A new branch is created for each task, starting from the develop branch. <br>
* **Hotfix:** A branch for fixing critical issues in production, starting from the main branch.

<br>

**Reference**  
After the category, there should be a **"/"** followed by the issue/ticket reference you're working on. If there is no reference, simply add `no-ref`.


**Description**  
After the reference, there should be another **"/"** followed by a description summarizing the purpose of this specific branch. This description should be brief and use both uppercase and lowercase letters.

<br>

By default, you can use the title of the issue/ticket you're working on. Just replace any special characters with "-".

In summary, follow this pattern when creating a branch:

![image2](https://github.com/user-attachments/assets/3a3384e5-2b24-4757-ac8d-d3d92ec7081e)

***

### Conventional Commits

There must be certain rules in place to ensure the commit history is readable. For this reason, we will add prefixes to give meaning to commits, thereby creating semantic commits.

**Format:**
* **Commit type:** Predefined prefixes.
* **Description:** Specify what was done, providing a short and clear description.
<br>

**These would be the prefixes:**

* **feat:** A new feature for the user.
* **fix:** Fixes a bug affecting the user.
* **revert:** Revert changes from a commit.
* **docs:** Changes to documentation or README.
* **refactor:** Code refactoring, such as renaming variables or functions.
* **chore:** Maintenance tasks, configuration, or updates necessary for the project.
* **test:** Adds tests or refactors an existing one (if unit tests are implemented or requested).
* **Optional:**
     * **BREAKING CHANGE:** A commit that introduces a breaking change in the footer.
<br>

**Length:**
The first line should not exceed 50 characters, and the body should be limited to 72 characters per line.
The following questions should be considered and answered when writing a commit message:

> 1. What is the purpose of these changes?
> 2. What effect did my changes have?
> 3. Why was the change necessary?
> 4. What are the changes referring to?
<br>

**Commit Structure**

After the colon, the commit description should consist of brief statements describing the changes.
Each statement should begin with a verb conjugated in the imperative form. Statements should be separated by a semicolon **(";")**.

In summary, there are two different ways to create a commit message in the Terminal:

**Basic:**

> git commit -m '<category: do something; do some other things>'

**Example:**
<br>

> feat: add new search feature<br>
> ^--^  ^--------------------^<br>
> │=====│<br>
> │=====└--> # Description of the changes<br>
> │<br>
> └──────> # Type of change<br>

**Detailed:**

> git commit -m '<category: do something>' -m '< do some other things>'

**Optional**
If included as a footer, a significant change MUST consist of the text in uppercase BREAKING CHANGE, followed by a colon, space, and description, e.g., 
> BREAKING CHANGE: environment variables now take precedence over config files.

**For example:**

> feat: allow provided config object to extend other configs.<br>
> BREAKING CHANGE: `extends` key in config file is now used for extending other config files.


***

### Pull Request

The name of the pull request should be the same as the associated card on the board. For example, `feature/ID-NroID/title-of-the-card`; for documentation or modifications to the README, use `doc/ID-NroID/title-of-the-card`.
<br>
**Pull Request Description:**

Each PR opened should have a short description or answer the following questions:

> 1. Trello Link
> 2. US - ID
> 3. What?
> 4. Why?
> 5. Who?

* **(Optional) Notes:** Comments that should be taken into account during code reviews regarding the pull request.

* **Developer:** Mention the developer who worked on the feature or documentation.

* **Code Reviews:** Mention the code reviewers assigned to the pull request; at least one to two code reviewers must be assigned, and the pull request must be approved.

* **Label:** Mention through a label whether it is a chore, revert, feature, hotfix, or doc.


***

### Tech Stack

> **Backend:** <br>
>  - **Languages:** C# <br>
>  - **Frameworks:** .NET 8 <br>
>
> **Database:** <br>
>  - **ORM:** Entity Framework Core <br>
>  - **Docker** <br>
>  - **PostgreSQL** <br>
>
> **Endpoint Testing:** <br>
>  - Postman, ThunderClient, RapidAPI Client <br>
>
> **Development Tools:** <br>
>  - **IDE/Code Editor:** Visual Studio, JetBrains Rider <br>
>  - **Version Control:** Git, GitHub <br>
>
> **API Documentation:** <br>
>  - Swagger UI <br>

***

**GIT FLOW APP**

![image](https://github.com/user-attachments/assets/da4a6411-381a-4e34-99fc-1e33f26f7e3c)


***

**LINKS**
- [Metodologia](https://docs.google.com/document/d/10qlJdG6Cl6jkuuCy3UOTq9M3eFkJzDfJ7K8IH_a32wg/edit?usp=sharing)
