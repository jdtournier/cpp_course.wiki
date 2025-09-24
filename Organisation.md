# How is this course organised?

The course runs over 10 weeks with 2 sessions per week. We will aim to have students practice hands-on for pretty much the whole of every session. This acknowledges the fact that students simply don't have the time (or motivation) to practice routinely outside the sessions, so we really need to capitalise on the time they spend in the sessions as much as possible. Moreover, the best way to learn is by practising, and having them work through problems in the session, with the ability to immediately ask us or TAs for help, is likely to be much more productive in the long run. 

To achieve this, the overall structure will be:
- preliminary reading ahead of every session (~30 minute reading time)
- a worksheet for students to run through for each session (~2h practice time)

The students will be using GitHub CodeSpaces, which provides them with their own cloud-based in-browser IDE - vastly simplifying the logistics. 


## GitHub CodeSpaces

This is relatively new functionality provided by GitHub. This is how it works (as far as I can tell): 
- Pick a particular branch of a particular repo
- Fire up a codespace on that branch (via the green button). You must be logged in for this to work.
- This launches a virtual machine hosted on the cloud (presumably on Azure servers), with that branch already checked out within the `/workspaces/repo_name/` folder. Note that this VM is per-user: every student will have their own codespace within which to experiment, and start in the same state (based on the contents of the branch they selected when starting the codespace)
- This cloud instance will run an in-browser version of VSCode, which is displayed within the user's browser. This provides all the necessary functionality: editor, terminal, file exploring sidebar, C++20-compliant compiler, sixel graphics support, debugger, ...
- These codespaces remain live for several weeks (6 weeks, I think). Students can close the browser and reconnect to their codespace at some later point, from the same or some other computer, whenever they want. This is done via that same green button. They will be notified 1-2 weeks before their codespace is due to be deleted, which (I think) is set 4-6 weeks after the last time they used it.
- If necessary, they can delete any of their codespaces and start from scratch, etc. 

We will use these in session for the students to run through the worksheets, and for the assignments. 

## Structure of this repository

### Pre-reading material

The pre-reading material will be stored on the `main` branch. This will be written in [Github-flavoured markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) format, one file for each session (e.g. `week_1A.md`). 

### Worksheets

The will be hosted on their own git branch. We will ask students to check out the necessary branch and launch their codespace from there. These branches only need to contain the worksheet itself, always called `README.md` (this will also be previewed straight away within the codespace at startup), and any other code or data files required to complete the worksheet. These branches should be split off from the `main` branch by creating them from the `codespace_template` branch (which is the bare-bones minimum containing the essential configuration for our codespaces to run correctly). 
