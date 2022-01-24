# 2. Bioinfo Prep 
**Objective:** make notes for the Bioinfo Prep Bookdown to refer to later, and thus prep for the upcoming quiz.
Sections to work through: Course Journal, Insights, Plagiarism & Academic Integrity, Data Backup, Network Etiquette, Technical Questions, Info Sources
 
<div class="time-estimate">
Time estimated: 2 h; taken XXX h; date started: 2022-01-23; date completed: 2022-MM-DD
</div>

## Progress
1. Course Journal 
* Made a template journal based on the [WikiText Template](https://bcb420-2022.github.io/General_course_prep/journal.html#wikitext-template), it is [0. Journal Template ](https://github.com/bcb420-2022/Inika_Prasad/wiki/BCB420-Journal#0-journal-template)


2. Insights
* Link to a new insights! page as a subpage of user page on the Student Wiki
* Create page in the correct namespace, not in the main space of the Wiki
* Add caregory tag
* Insights template can include: title, context, insight, date

3. Plagiarism & Academic Integrity 
* Time estimated: 20 minutes, started on 21:10, 2022-01-23
* Contextualize your attributions: inspired by, based on, according to, following, see also, etc. 
* What's a "text tag" to organize citations? 
* If you're citing code, add the citation in a comment 
* Link to the original source, and the URL alone isn't enough 
* Use StackOverflow! But link the post and author
* Use APA Citation format: 
* Falsifying code output is called "concoction" and BAD IDEA
 


# 1. Setup and Installing Docker
Objective: Complete task 1 for BCB420 due 2022/01/14.

Estimated duration: 3 hours
Taken: 4 hours 

## Procedure 
This includes 
1. Start course journal on your repo wiki. **Done**
1. Add links to your wiki and repo to the main Student Wiki page (Links to an external site.) **Done**
1. download and install docker (Links to an external site.) **Done**
1. create a new image and container from the bcb420 Dockerfile **Done, just the notebook has been a problem**
1. Document your progress as a new entry in your journal **Done**

## Process 
* I haven't used github in nearly 1.5 years, getting familiar takes time.
* Accidentally forked the Student Wiki – delete it when you are certain you won't delete anything else accidentally.

* Started course journal. URL contains Inika_Prasad so it seems to be in my userspace. 
* Tried editing the Student Wiki, and was unable to. Noticed that the invitation for doing so was separate from the one given for the course. Editing was succesful thereafter. 
* Followed [Install Docker](https://www.docker.com/products/docker-desktop). It was an intuitive process. 

* Creating image and container from bcb420 Dockerfile. 
Attempted following instructions on [R Basics Wiki](https://bcb420-2021.github.io/R_basics/r-install.html#macos-linux). 
Error message `zsh: permission denied: /Users/inikaprasad/Desktop/BCB420`
Cannot gain access to the file, may have to change system permissions. In the meantime, creating the image using the following code from [R Basics](https://bcb420-2021.github.io/R_basics/r-install.html#macos-linux)

`docker run -e PASSWORD=changeit --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2022`

* Create first notebook using Docker 
Reached login page, but upon adding in username and password, the following error message appeared: 
`Could not connect to the R Session on the RStudio Server. Unable to connect to service (1)`

* Troubleshooting
Installing Rosetta improves performance for Docker according to the [Setup Guide](https://docs.docker.com/desktop/mac/install/)
` softwareupdate --install-rosetta` in Terminal

I just tried restarting Docker and there are far more containers there than originally. Possible that it just takes a little longer than I expected. 
There are 4 containers running, amongst which this seems to be the right one: 
**intelligent roentgen** risserlin/bcb420-base-image:winter2022 _Port 8787_

Comes with the warning `Image may have poor performance, or fail, if run via emulation`

Clicking **opening in browser** gives same error message. Port is correct (8787) and container is running. 

## Next steps:
Try making a notebook. Perhaps restarting the computer will help with performance. 

# 0. Journal Template 
**Objective:**
<div class="time-estimate">
Time estimated: 2 h; 
taken XXX h; 
date started: 2022-MM-DD; date completed: 2022-MM-DD
</div>

## Progress 
Task 1: 

Task 2:

## Conclusion & Outlook
* What I learned 

Next steps: 

## Footnotes & References 
Material adapted from 