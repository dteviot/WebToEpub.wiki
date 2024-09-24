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


4. Set git credentials `git push` will prompt an login screen.
5. Set name and email
```
git config --global user.name "<your name>"
git config --global user.email "<your email>"
```
5. run `npm install` & `npm run lint` to check if everything works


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

https://github.com/user-attachments/assets/8274a97a-d092-41fb-a578-390103daeb0f

### Make your changes
Example: (Doesn't really create a new parser)

https://github.com/user-attachments/assets/4e8342f0-b0d8-4fb3-a430-9ce91945ed92

### Test your changes and fix errors
`npm run lint` can give errors that need to be fixed before they are accepted.

https://github.com/user-attachments/assets/c8937623-03e1-486a-8b5e-f54be4b445ce

### Publish your changes/ branch
Only commit the changes you made not files that got automatically created from npm.
```
git add <your_changed_fiels>
git commit -m "<commit message>"
```
example:
```
git add plugin/js/parsers/xyParser.js
git add plugin/popup.html
git commit -m "Add xyParser"
git push
```
https://github.com/user-attachments/assets/8a43a889-d27f-488d-bcdf-7a4a7b2515df

### Create Pull request

https://github.com/user-attachments/assets/1fa32a93-8240-4a5a-95ac-2c890dc3e312


