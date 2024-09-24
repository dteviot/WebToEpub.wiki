# Windows
## Installing various programs
### Visual Studio Code
Download & Install Visual Studio Code
[https://code.visualstudio.com/Download](https://code.visualstudio.com/Download)

https://github.com/user-attachments/assets/ae227683-158a-447b-a81c-17257c978748

### Git
Download & Install Git
[https://git-scm.com/download/win](https://git-scm.com/download/win)

https://github.com/user-attachments/assets/484f50b6-c670-417f-b56b-46cdcd628be6

### npm (node.js)
Download & Install node.js
[https://nodejs.org/en/download/prebuilt-installer](https://nodejs.org/en/download/prebuilt-installer)

https://github.com/user-attachments/assets/dd7edd33-027e-4640-8ca5-0ef58cceda8b

# Development
## Preparations
1. Create a fork of [WebToEpub](https://github.com/dteviot/WebToEpub) in github.
2. Clone the fork to your pc
3. Set up upstream remote branch
All commands:
```
git clone https://github.com/<your_name>/WebToEpub.git
cd WebToEpub
git remote add upstream https://github.com/dteviot/WebToEpub.git
git fetch upstream
```

https://github.com/user-attachments/assets/efddc839-d452-47dc-bbce-04e154edabbd

4. run `npm install` & `npm run lint` to check if everything works

## Creating changes
### Create new branch
To track the changes you make create a branch with a name that reflects these changes.
Example:
"Add xyParser"
The new branch gets created from the remote upstream/ExperimentalTabMode branch.
```
git fetch upstream
git checkout -b <new_branch_name> upstream/ExperimentalTabMode
```
In the video the Visual Studio Code gui is used to create the new branch.

Missing content...
