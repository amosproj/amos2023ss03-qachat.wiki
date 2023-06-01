**Author:** Amela Pucic, Emanuel Erben
**Date:** May 2023

## Take look into the [PEP 8- Syle Guide for Python](https://peps.python.org/pep-0008/)
## Code Layout
- use default formatter on PyCharm (Ctrl+Alt+L)


## Naming Conventions 🐍
- descriptive names for variables, functions, classes
- snake_case
- Variable names start with lowercase letters
- Class names begin with upper case letters
- function names begin with lowercase letters
- global constants completely in capital letters

## Function Conventions
- Function description using ''' ''' Multi-Line Comments at the beginning of the function
  - (Optional) Description: 
  - Input: 
  - Output:
  - (Optional) additional Information:
- Metrics:
  - maximum number of function parameters: 5

## Comments
- keep it short and clear
- do not leave unnecessary code as comment
- use TODO comments

## Inclusion of MIT license in the source code
- use the [REUSE SOFTWARE](https://reuse.software/) format to declare license and copyright
  - [Documentation](https://reuse.readthedocs.io/en/latest/)
  - [Tutorial](https://reuse.software/tutorial/)
  - [API](https://api.reuse.software/info/git.fsfe.org/reuse/api)
- Each file needs to contain SPDX-FileCopyrightText and SPDX-License-Identifier tags in the header

   <pre><code>
   /*
   * SPDX-License-Identifier: MIT)
   * SPDX-FileCopyrightText: 2023 firstname lastname <email>
   * SPDX-FileCopyrightText: 2023 firstname lastname <email>
   */ </code></pre>


## GIT
- just push code that compiles
- Use only one account and one email
<pre><code>
//to check actual name or email
git config --list

//to change name or email
git config --local user.name "firstname lastname"
git config --local user.email "email"
</code></pre>
- Git Commit Sign-off
<pre><code>
git commit -m "Text" --signoff
</code></pre>
- Pair Programming
Ther must be an empty line between the commit text and the Co-authored-by. Also be carefull with the empty space between the name and the email at the authors.
<pre><code>
git commit -a -m "Text

> Co-authored-by: firstname lastname &lt;email&gt;
> Co-authored-by: firstname lastname &lt;email&gt;
"
</code></pre>

## Development-Rules

*Branch Rules & Integration*

1. When developing a new Feature / Working on an Issue with fragments that get uploaded, create a new brnach from the main branch with follwing naming shema: **category/IssueNumber_Feature_name**

- category is one of the following: fix / feature / refactoring / doc 
- IssueNumber: The number the issue has in the github project board, to better track branches to issues
-  Feature_name: the last part of the branch name is the feature name. This should give a short understandable summary of the feature/issue

2. Before integrating the code into the main-branch, a Pull-Request must be created, that at least one other developer reviews with a an "Approve"-Review and no outstanding requested changes.

3. Furthermore a branch is only then merged into main, when it is tested and will not break the project.

4. If checks are implemented, check if they run sucessfully
