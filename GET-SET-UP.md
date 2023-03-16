Set up the fork, make a branch and create pull requests


CREDITS:

We took the steps from the below open source project. We changed only what was needed to adapt to our project. 
https://github.com/auxfuse/hackathon-git-labs/blob/main/basic.md


**N.B**
---
**1st STEPS FOR OUR PROJECT**
* Create an env.py file in the root 
* get the info from Rachel for database and secret key (Cannot add here for security reasons)
* In terminal add **pip3 install -r requirements.txt** this adds everything from the requirements into your workspace.
* PIN the repository

SETUP NEXT STEPS (after successfully forking the repository and creating your branch):
1. create an env.py file at the root directory
2. check / add that env.py file is listed in the .gitignore file
3. go to our googlesheets, sheet1 and copy column B, lines 15 to 18 and pasted this code block to your env.py file; save.
4. the next steps are all done using the terminal (i did pip3 freeze after every install to avoid running into errors):
    step 1: pip3 freeze > requirements.txt
    step 2: install Django==3.2.18
    step 3: pip3 freeze > requirements.txt
    step 4: pip3 install dj_database_url==0.5.0 psycopg2
    step 5: pip3 freeze > requirements.txt
    step 6: pip3 install django-allauth==0.52.0
    step 7: pip3 freeze > requirements.txt
5. finally, try python3 manage.py runserver -- you should be able to open a live server locally, ie, Port 8000
At the moment, we don't have a home app yet, so you'll only see the 404
---


Get started! Make your first PR

## 👇 Participant steps: 👇

### **1. Project Setup**
---
- Fork the repo. Super simple here, go to [the repo](https://github.com/rachel-o-donnell/rising-women), and click on the "Fork" button in the top right of the screen. The window should then refresh, and you should be redirected to your newly created Fork of the project.

    🍴 <-- So what is a fork? It's a copy of the original repository. But one that you own. Any changes you make to the project in the fork won't affect the original. To affect the original, continue following the steps below to make a Pull Request! 😉 [Learn more about Forks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-forks)

- Go to your preferred IDE/Editor and clone the Forked repo.
    - Go to the forked repository in Github. This can be found in your account, under "repositories".

go to the forked repository and click on the green "Gitpod" Extension button to open the project for editing.

- Your project should already be opened in your preferred IDE/Editor at this point, but just in case. Open your IDE/Editor, and then open the project. 😀

- Before doing any code, lets open a terminal/command line.

- (IF NOT USING GITPOD) 
Set the upstream by running this command `git remote add upstream https://github.com/rachel-o-donnell/rising-women`, in your opened terminal/command line.

    - We can then check to ensure that the remote has been added correctly by running `git remote -v` in the terminal. And you should get this type of response.
    ```
    $ git remote -v
    origin    https://github.com/YOUR_USERNAME/hackathon-git-labs.git (fetch)
    origin    https://github.com/YOUR_USERNAME/hackathon-git-labs.git (push)
    upstream  https://github.com/auxfuse/hackathon-git-labs.git (fetch)
    upstream  https://github.com/auxfuse/hackathon-git-labs.git (push)
    ```
IF USING GITPOD 
**N.B**: If you are using Gitpod, and you open the forked repository using Gitpod this step will be done for you by default. But make sure to double check using the `git remote -v` command. 😀

    The _"origin"_ in the above snapshot is your Forked repository. The _"upstream"_ is the link we just set so that our newly Forked repository can _**see**_ the original repository and vice-versa. Lots of thought here, and it does take a bit of getting used to! So stick with it. 🤔💭 Basically all we are doing here, is setting up the relationship between the original repository and the fork. 🤝 Without this step, we can't make a Pull Request.

    - Our last step before we jump into the project is to Create a branch.
    - A branch is another layer of security for us to lean on. It's a diverging path from the main branch that exists by default in every repository. [Learn more about Branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches)
    - Inside your terminal/command line in your IDE/Editor, run this command: `git checkout -b branch-name`, replacing the "branch-name" with something more unique to you.
    - This command creates a branch, and automatically moves you into that branch 😁.
    - Lastly, we need to tell Git that this new branch is to be the current **tracked** branch. Back into our terminal, we now run: `git push -u origin branch-name`. 🌿🌳

**_All of the initial git setup is done. All in all, if you follow this to the letter, this is a few minutes of work._ 😅 _Crazy to think of something you do regularly just by muscle memory alone, when viewed in the written word, is quite a lengthy process._ 🤯🧠**

### **3. Git and The Pull Request**
---
- Add all your work to the branch using `git add .`, using the terminal/command line in your IDE/Editor. 
- Commit it using `git commit -m "meaningful commit message here"`.
- Push your work using `git push`. 👋 And say goodbye to your IDE/Editor for now....because now it's time to go to our Forked Repository in our Github account 💻😁.
    - At this stage, if you didn't earlier, you might be reminded to set the branch as the current trackable option. In that case just run `git push -u origin branch-name`. 🌿🌳 Don't worry, the terminal is very good and will tell you if it needs to be set or not.

We are almost there!

- Go to the original repo: https://github.com/rachel-o-donnell/rising-women 
- From here, click on the "Pull requests" tab, located in the top navigational menu of the repository.


    - As long as you have followed all the steps above to this point, you should see a banner at the top of this screen with a Green Github Button saying "Compare & Pull Request".

    **N.B**: If you do not see this, make sure that you have added, committed, and pushed your work to a branch within your forked repository.


- Click on the green button, "Compare & Pull Request" to start the PR process.
    - You should see the following, and more so you should see the PR Template information in the "Write" tab.


- On this screen we have multiple things going on, but the main thing is to follow the template and replace the values with your own.
- When you are ready, click on "Create pull request". 🎉💥💥🎉

### **4. Closing comments:**
---
And Voila! Well done...you've just added your very first Pull Request. So what happens now?

Now, your PR will go through some simple checks and balances, and if all is satisfied it will be approved and merged by one of your team mates.


This is just the start. Get your PR in, wait for it to be reviewed/approved/merged. And then throw your efforts at adding another PR, but this time following along to the [Intermediate Guide](intermediate.md), 



🤜 Thank you! 😀


