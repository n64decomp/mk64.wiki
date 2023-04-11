# Creating a Github PR

Fork the project and navigate to it.  
![image](https://user-images.githubusercontent.com/7255464/231159023-0b328a33-87c7-474e-b24b-ce186027ab6b.png)

Notice the default branch of `master`  
![image](https://user-images.githubusercontent.com/7255464/231159181-24f957b5-9b1f-496d-811a-7c4a306c164b.png)

Never modify the master branch, doing so will create conflicts with the base repo. Only use it to sync/update the fork to the latest version (commit).

Instead, create a new branch to work off.  
![image](https://user-images.githubusercontent.com/7255464/231161836-04075ecb-9854-44cf-b351-01a5502d7a42.png)

Open a terminal and clone the fork
```
mkdir <branch_name>
cd <branch_name>
git clone --branch <branch_name> https://github.com/USERNAME/mk64
cd mk64
```

Now open this folder using VSCode's WSL mode. See https://code.visualstudio.com/docs/remote/wsl-tutorial for more info.

VSCode will track the changes made in the `Source Control` tab.
![image](https://user-images.githubusercontent.com/7255464/231180317-cda0ad84-e94e-4117-8462-0659e3832141.png)

## Sync Changes to Online Branch
Stage the changes in the `Source Control` tab.
![image](https://user-images.githubusercontent.com/7255464/231180903-bb7db584-9b7e-40e8-a3d1-6a7bf892ad40.png)

In the input box that says `Message` type in a commit name then hit enter.  

Finally, click the `Sync` button to merge the changes with the online branch.

## Submitting a PR
Goto the mk64 repo on Github. Either the base repo or the fork will work. A UI panel will pop up saying you made changes recently and if you would like to create a `Pull Request` click the buttons and follow the steps.

The UI looks similar (but not exactly) to this
![image](https://user-images.githubusercontent.com/7255464/231182040-c53e4e45-a4e3-430c-a2f0-c0ed57506450.png)

Now your PR will show up in the Pull Requests tab on the base repo. After an extensive review and requested changes have been made, a reviewer can merge the changes into the base repo.