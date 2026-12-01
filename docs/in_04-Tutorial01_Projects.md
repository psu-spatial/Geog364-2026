# (PART\*) [.]{style="color: white;"} {.unnumbered}

# (PART\*) **TUTORIALS** {.unnumbered}



# Projects/Starting each lab {#T1_Projects}


## What are projects {#T1A_ProjectIntro}


[WE WILL BE MAKING A NEW PROJECT FOR EACH LAB]{.underline}

An R Project is a home folder for all the files, scripts, data and output connected to one piece of work, such as Lab 1 or your lab project. Instead of saving files in lots of different places and then struggling to tell R where to look, the Project keeps everything together.

-   On the Posit Cloud, "a project" means a 'new version of R opens'

-   On the Desktop, "a project" you will have a single folder for each lab. Inside that will be your code, your data/images etc and a special .RProj file that you will use to open R.

Here’s why projects are so useful:

-   Consistency across computers: If you move from Posit Cloud to a lab computer or your own laptop, you only need to copy the Project folder. Open it, and everything inside will still “know where it lives.”

-   No messy file paths: You won’t have to keep typing or updating long folder names. R will automatically treat your Project folder as the starting point.

-   Everything is organised: Each lab, assignment, or project has its own container, so your work never gets tangled.

-   Easy to share or back up: You can zip up the folder, send it, or store it in GitHub/OneDrive, and it will still work when reopened.

Watch this video to find out more: (4 mins)

![](./index_images/im_T1_ProjectVideo.png){width="600"}*(link here if it's not working: <https://www.linkedin.com/learning/learning-the-r-tidyverse/why-should-you-use-projects-in-rstudio?u=76811570>, you will need to log into Penn State)*

<br>
------------------------------------------------------------------------

<br>


## Projects using posit Cloud {#T1_ProjectsCloud}

1.  **Go to this webpage. <https://login.posit.cloud/login>**
    -   You can get here from any web-browser and you do not need a special computer.
    -   When you log in, you should see a dashboard like the one below.\
2.  **Make a new project by clicking the button on the top right. This will open a window containing R-Studio.**
    -   You can open different projects in different tabs on your browser.
3.  **Returning to your lab projects on the cloud is very easy. Just go back to** <https://posit.cloud/content/yours>

<div class="figure" style="text-align: center">
<img src="./index_images/im_T1_ProjectCloud.png" alt="*The Cloud dashboard*" width="90%" />
<p class="caption">(\#fig:im-T1-ProjectCloud)*The Cloud dashboard*</p>
</div>

<br>
------------------------------------------------------------------------

<br>

## Projects on your desktop {#T1_ProjectsDesktop}

1.  Make a folder called GEOG-364 in an easy to access location on your computer. This is where all of your labs will live for this course.  
    
<br>

2.  Inside this, make a folder called Lab 1 (or Lab 2, Lab 3 etc).  Put any code and data required for this lab (from canvas) into this folder.

<br>

3.  Now open R-studio (NOT R!). You should have updated to the most recent version <br>

<img src="./index_images/im_T1_StartupLogos.png" alt="" width="80%" style="display: block; margin: auto;" />

<br>

4.  To make a project, go to the Main File menu at the [very top left]{.underline} and click `New Project` <br>\

5.  Then click `Existing Directory` <br>\

<img src="./index_images/im_T1_Projectcreation1.png" alt="" width="100%" />

6.  Click browse, then find your Lab 1 folder on your computer. Find it and click open. You do not need to select a specific file inside it. just go inside the folder and click open.

<img src="./index_images/im_T1_Projectcreation2.png" alt="" width="100%" />


7.  Finally, press `Create Project`.  Your screen should subtly change (see below) <br>

------------------------------------------------------------------------

<br> 

### How to check you are running your project

If you have any errors, this will be the first thing I check, so you may as well check first!

-   R will change slightly. If you look at the top of the screen in the title bar, it should say something like *Lab1 - R Studio* at the top and at the top of each quadrant

-   The Files tab should now show your project folder. R-Studio is now "looking" inside your Lab 1 folder, making it easier to find your data and output your results. (for people who have used R before, you no longer need to setwd() or write the location on your data).

- The icon at the bottom of your screen will have changed.

<div class="figure">
<img src="./index_images/im_T1_Projectcheck.png" alt="How to check you are in a project" width="100%" />
<p class="caption">(\#fig:im-T1-Projectcheck)How to check you are in a project</p>
</div>


<br>

------------------------------------------------------------------------

<br>

### Returning to your lab project

Imagine that you get halfway through your lab and your computer dies. How do you get back to your Lab work? Try this now. Close down R-Studio.

There are two ways to reopen a lab project. Lets use an example of Lab 1.

#### From your computer

1.  Don't open R-Studio! Instead , navigate on your computer to your *GEOG364/Lab1* folder.

3.  Double click on the `Lab1.RProj` file. *Look for the RPROJ file type!* DO NOT DOUBLE CLICK THE RMD FILE

This will reopen R-Studio for that specific lab, so you can continue where you left off. It means you can also open several versions of R studio for multiple labs, which can be very useful in staying sane

<img src="./index_images/im_T1_Projectopen.png" alt="" width="100%" />

#### From inside R-studio.

Alternatively you can open R-Studio, 

 - Then navigate to File → Open Project and find the .RProj file for your lab.
 
 <br> 
 
 - OR, look at File → Recent projects and you might just see your lab there, especially if you have worked on it recently.
 
<img src="./index_images/im_T1_Projectopen_inside1.png" alt="" width="100%" />
 
Or 

<img src="./index_images/im_T1_Projectopen_inside2.png" alt="" width="100%" />
