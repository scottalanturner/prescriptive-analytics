# Homework 0: Set Up GitHub

In this homework you build your own homework repository on GitHub, practice turning in a notebook, and submit your first link. You will use the same repository and the same steps for every assignment in this course.

**Time:** about 60 minutes

**You need:** a computer with a web browser, an email account and a free Google account. You do not need to install anything or know how to program.

GitHub and Google change their buttons from time to time. If your screen doesn't match a step, take a screenshot and ask an AI assistant where the button went, or ask your instructor.

Want to see where you're headed? Here is a [finished sample](https://github.com/scottalanturner/prescriptive-analytics-homework). Use it to check your setup, and write your own words.

**On this page**

- [Six words to know](#six-words-to-know)
- [What makes a README useful](#what-makes-a-readme-useful)
- [Steps 1 to 10: set up and submit Homework 0](#step-1-create-your-account)
- [For every assignment after this](#for-every-assignment-after-this)
- [What your instructor looks for in each assignment](#what-your-instructor-looks-for-in-each-assignment)
- [Submission checklist](#submission-checklist)
- [If something goes wrong](#if-something-goes-wrong)

## Six words to know

| Word | What it means |
| --- | --- |
| **Repository** (or "repo") | An online home for a project. Yours will hold all of your homework. |
| **Folder** | Works like a folder on your computer. Each assignment gets its own. |
| **README.md** | The page GitHub shows when someone opens a folder. This is where you explain your work. |
| **Commit** | Saving a change to GitHub, with a short note about what you changed. |
| **Notebook** | A file that mixes writing, code and charts on one page. Its name ends in `.ipynb`. Every assignment in this course is a notebook. |
| **Google Colab** | A free website that opens and runs notebooks, so you don't have to install anything. |

There are two repositories in this course, and they are easy to mix up:

- **`prescriptive-analytics`** belongs to your instructor. You read lessons and open assignments there. You can't save your work in it.
- **`prescriptive-analytics-homework`** belongs to you. You create it in Step 2, and all of your work goes there.

## What makes a README useful

A README is the first thing people read, and often the only thing. Someone who has never heard of this class should be able to read yours and understand your work without opening another file. The name of the assignment or a single sentence is not enough.

A useful README answers four questions:

1. **What is this?** The decision or problem, in plain words.
2. **What did you do?** The steps you took and the tools you used.
3. **What is in here?** Each file, and what it is for.
4. **What did you find?** Your recommendation or results, with numbers or pictures.

| Not useful | Useful |
| --- | --- |
| "Homework 4" | "This homework schedules front-desk staff at a clinic across eight shifts." |
| "I built a model." | "I built a model that meets patient demand in every shift at the lowest cost." |
| "See the notebook." | "`notebook.ipynb` has the model, the charts and a one-page summary for a manager." |

## Step 1: Create your account

1. Go to [github.com](https://github.com) and sign up. If you already have an account, sign in and go to Step 2.
2. Pick a username you would be comfortable showing an employer. Your homework will be public, so you don't have to use your full name.
3. Open the email GitHub sends you and verify your address.
4. Save your password somewhere safe. You need this account all semester.

**You should see:** your GitHub home page, with your profile picture in the upper-right corner.

## Step 2: Create your repository

You do this once. All of your homework goes in this one repository.

1. In the upper-right corner, click the **+** and choose **New repository**.

   ![The plus menu with New repository as the second choice](images/step2-plus-menu.png)

2. For **Repository name**, type exactly `prescriptive-analytics-homework`.
3. Set the visibility to **Public**. If it is private, your instructor can't open your work.
4. Turn **Add README** on.
5. Leave everything else alone. Your page should match this one, with your own username as the owner:

   ![The new repository form with Public visibility and Add README turned on](images/step2-new-repository.png)

6. Click **Create repository**.

**You should see:** a page titled `prescriptive-analytics-homework` with one file in it, `README.md`. It has nothing in it yet but the name. You will write it in Step 8.

![A new homework repository with one README.md file](images/step2-result.png)

## Step 3: Create your Homework 0 folder

GitHub has no "new folder" button. You make a folder by typing its name and a slash in front of a file name.

1. On your repository page, click **Add file**, then **Create new file**.

   ![The Add file menu with Create new file circled](images/step3-add-file.png)

2. In the file name box, type exactly:

   ```text
   hw0-hello-github/README.md
   ```

   When you type the `/`, the first part turns into a folder.

3. Copy this into the large box below the file name:

   ```markdown
   # Homework 0: Hello GitHub

   **Name or GitHub username:** your name  
   **Course:** ISYS 320U Prescriptive Analytics  
   **Date:** today's date

   ## About this homework

   Explain what this homework is and what its goal was. Write it for someone who is not in this class.

   ## What I did

   1. List the steps you took, in order.
   2. Say what you made in each one.
   3. Add as many steps as you need.

   ## Files in this folder

   - `notebook.ipynb`: say what it shows
   - `screenshot.png`: say what it shows

   ## Results

   Describe what you ended up with.

   Your screenshot will go here in Step 7.
   ```

4. Your page should look like this. Check the folder name, then click **Commit changes...**.

   ![The new file page with the folder name hw0-hello-github and the Commit changes button circled](images/step3-new-file.png)

5. Choose **Commit directly to the `main` branch**, then click **Commit changes**.

   ![The commit window with Commit directly to the main branch selected](images/step3-commit.png)

**You should see:** a folder named `hw0-hello-github` with `README.md` inside it.

![The hw0-hello-github folder with README.md inside it](images/step3-result.png)

## Step 4: Fill in your README

1. Open the `hw0-hello-github` folder. Your README shows below the list of files.
2. Click the **pencil** icon at the upper right of the README to edit it.

   ![The pencil icon circled at the upper right of the README](images/step4-pencil.png)

3. Replace the placeholder text with real information about your work. You can read ahead to see what the notebook and screenshot will be. Check your writing against the four questions in [What makes a README useful](#what-makes-a-readme-useful). Keep the `#` signs, because they make the headings. Leave the last line for Step 7.
4. Click **Preview** to see how the page will look.

   ![A filled-in README in the editor with the Preview tab circled](images/step4-edit.png)

5. Click **Commit changes...** and commit directly to `main`.

**You should see:** your writing on the page, with large headings and no `#` signs showing.

## Step 5: Run a notebook and download it

Every assignment in this course is a notebook that you open from your instructor's repository, complete in Google Colab and download. This step is a practice run with a notebook from Lesson 1. You don't need to understand the code. The notebook says there is nothing to hand in, but for Homework 0 you do turn it in.

1. Open the [Lesson 1 analytics continuum notebook in Colab](https://colab.research.google.com/github/scottalanturner/prescriptive-analytics/blob/main/Lesson01/lesson01_concept01_analytics_continuum.ipynb) and sign in with your Google account.
2. Click **Copy to Drive**. A new tab opens with your own copy. **Work only in that new tab.** Changes you make in the original tab are lost when you close it.

   ![The Colab toolbar with Copy to Drive circled](images/step5-copy-to-drive.png)

3. Double-click the title at the top of the notebook. Add a new line under it that says `Completed by` and your name, then click anywhere outside the box. This is how you type your answers in every assignment.
4. Open the **Runtime** menu and choose **Run all**. Wait until every block of code has finished. This can take a minute or two.

   ![The Runtime menu with Run all circled](images/step5-run-all.png)

5. Scroll from top to bottom. You should see charts and no red error messages.
6. Choose **File > Download > Download .ipynb**. Don't choose `.py`, which leaves out your writing and charts.

   ![The File menu with Download and Download .ipynb circled](images/step5-download.png)

7. Find the file on your computer and rename it to exactly `notebook.ipynb`.

**You should see:** a file named `notebook.ipynb` on your computer. Don't double-click it. Your computer probably can't open it, and that is fine.

## Step 6: Upload your files

1. Take a screenshot of your repository page on GitHub.
2. On your computer, rename it to `screenshot.png`. Use lowercase letters and no spaces.
3. On GitHub, open the `hw0-hello-github` folder. **Check that you are inside the folder before you continue.**
4. Click **Add file**, then **Upload files**.

   ![The hw0-hello-github folder with its name, Add file and Upload files circled](images/step6-add-file.png)

5. Drag `notebook.ipynb` and `screenshot.png` onto the page and wait for both to finish uploading.
6. Choose **Commit directly to the `main` branch**, then click **Commit changes**.

   ![The upload page with a file listed and Commit changes circled](images/step6-upload.png)

7. GitHub takes you back to the main page of your repository. Open the `hw0-hello-github` folder again.
8. Click `notebook.ipynb`. Check that your name and the charts are there. Large notebooks can take a few seconds to appear.

**You should see:** three files in your folder: `README.md`, `notebook.ipynb` and `screenshot.png`.

## Step 7: Show the image in your README

1. In your `hw0-hello-github` folder, click the **pencil** icon on the README.
2. Under **Results**, replace the placeholder line with:

   ```markdown
   ![My repository page](screenshot.png)
   ```

   The name in parentheses must match your file name exactly, including capital letters. Keep a blank line above and below it.

   ![The image line under the Results heading, circled](images/step7-image-line.png)

3. Commit directly to `main`.

**You should see:** your screenshot on the page, not a broken image icon.

## Step 8: Write your repository's front page

The `README.md` at the top of your repository is its front page. Right now it only says `prescriptive-analytics-homework`, which tells a visitor very little. Employers may look here first, so make it useful.

1. Click `prescriptive-analytics-homework` at the top of the page to go to the main page of your repository.
2. Click the **pencil** icon on the README.
3. Delete what is there, copy this in and replace the placeholder text:

   ```markdown
   # Prescriptive Analytics Homework

   This repository holds my homework for ISYS 320U Prescriptive Analytics at (school), (semester). Explain in two or three sentences what prescriptive analytics is and what kind of work a visitor will find here.

   ## Homework

   | Homework | What it is about | Tools used |
   | --- | --- | --- |
   | [Homework 0: Hello GitHub](hw0-hello-github/) | Say what you did and what you made | GitHub, Google Colab |

   ## How this repository is organized

   - Each homework has its own folder, named with its number and topic.
   - Open a folder to read its README, which explains the work, lists the files and shows the results.
   ```

4. Click **Preview** to check the page, then commit directly to `main`.
5. Click the Homework 0 link in your table to make sure it opens your folder.

**You should see:** a front page that explains your repository and links to Homework 0.

![A finished front page that describes the repository and has a table linking to Homework 0](images/step8-front-page.png)

## Step 9: Test your link

1. Open your `hw0-hello-github` folder on GitHub.
2. Copy the address from the browser's address bar. It should look like this:

   ```text
   https://github.com/your-username/prescriptive-analytics-homework/tree/main/hw0-hello-github
   ```

3. Open a private or incognito window and paste the address. This shows you what your instructor will see.

**You should see:** your folder and your finished README, without signing in. If you see a 404 page, go to [If something goes wrong](#if-something-goes-wrong).

A finished folder looks like this. In a private window, the top of the page shows a **Sign in** button instead of a profile picture.

![A finished Homework 0 folder with a README that explains the work](images/step9-folder.png)

<!-- COURSE SITE: Step 10 is the only place that names Canvas. Swap this step if the course uses something else. -->

## Step 10: Submit the link in Canvas

1. In Canvas, open the **Homework 0** assignment and click **Start Assignment**.
2. Paste the folder link from Step 9 into the **Website URL** box.
3. Click **Submit Assignment**.

**You should see:** a confirmation that your assignment was submitted. Your work isn't turned in until you do this, even if it is already on GitHub.

<!-- END COURSE SITE -->

## For every assignment after this

You already have a repository, so don't create another one. Use the same one all semester, add a folder for each assignment and submit the **folder** link.

**Do the work**

1. Open the assignment from the table below and read its page from top to bottom.
2. Click the **Open in Colab** button, then **Copy to Drive**. Work in your copy.
3. Double-click the first cell and put in your name and the date.
4. Search the notebook for `TODO` with Ctrl+F, or Cmd+F on a Mac. Each one marks a place where you need to write an answer or change a value. Erase the word `TODO` when you finish it.
5. When you think you are done, choose **Runtime > Restart session and run all**. This proves your notebook works from a clean start.
6. Fix any red error messages, then run it again.
7. Choose **File > Download > Download .ipynb** and rename the file to `notebook.ipynb`.

**Turn it in**

1. In `prescriptive-analytics-homework`, click **Add file**, then **Create new file**.
2. Type the folder name from the table, then `/README.md`. Paste in the README starter below, fill it in and commit to `main`.
3. Open the new folder and upload your files into it.
4. Click `notebook.ipynb` on GitHub and check that your answers and charts are there.
5. Add a row for the assignment to the table on your repository's front page.
6. Test the folder link in a private window, then submit that link.

| Assignment | Your folder name | Files to upload |
| --- | --- | --- |
| Homework 0: Hello GitHub | `hw0-hello-github` | `notebook.ipynb`, `screenshot.png` |
| [Assignment 1: Conference Travel](../01ConferenceTravelDecisionAnalysis/) | `hw1-conference-travel` | `notebook.ipynb` |
| [Assignment 2: Resource Allocation](../02ResourceAllocationSensitivity/) | `hw2-resource-allocation` | `notebook.ipynb` |
| [Midterm Project](../Midterm-Project/) | `midterm-project` | `notebook.ipynb` |
| [Assignment 3: Logical Policy Mapping](../03LogicalPolicyMapping/) | `hw3-policy-mapping` | `notebook.ipynb` |
| [Assignment 4: Scheduling](../04SchedulingInYourDomain/) | `hw4-scheduling` | `notebook.ipynb` |
| [Final Project](../Final-Project/) | `final-project` | `notebook.ipynb`, and `slides.pdf` or `slides.pptx` |

### README starter

```markdown
# Assignment number and title

**Name or GitHub username:** your name  
**Course:** ISYS 320U Prescriptive Analytics  
**Date:** today's date

## About this homework

What decision is this about, who makes it and why does it matter? Write it for someone who is not in this class.

## What I did

List the main steps, from framing the decision to making a recommendation. If you used AI, say which tool and what for.

## Files in this folder

- `notebook.ipynb`: my completed notebook, with all results and written answers

## Results

State your recommendation in two or three sentences, with the numbers that support it. A reader should understand it without opening the notebook.
```

## What your instructor looks for in each assignment

This is not a programming course. The models and charts in the notebooks already work, and you may use AI to help. You are graded on whether you understand the decision, use the course terms correctly and can explain what the results mean.

These apply to every assignment:

- **Specific to you.** If your answer could be pasted into another student's notebook and still fit, it isn't finished. Use your own numbers.
- **Explained, not repeated.** Output from the code is not an answer. Say what it means and why it came out that way.
- **Written for a manager.** A reader with no technical background could follow your writing and act on it.
- **Complete.** No `TODO` is left in your answers or the code, and every cell runs from top to bottom with no errors.
- **Turned in correctly.** The folder opens from your link and has a filled-in README.

### How Assignments 1 to 4 are graded

All four use the same five-part rubric, worth 100 points.

| Part | Points | The question it asks |
| --- | --- | --- |
| Set up the decision | 25 | Did you describe a specific situation and sort the choices, goals, limits and numbers correctly? |
| Explain the result | 25 | Did you say what the result is, and why, with your own numbers? |
| Handle a change or conflict | 25 | Did you say what changes, what it costs and what you would do about it? |
| Tell someone what it means | 15 | Could your manager act on your summary without reading the rest? |
| Finished and turned in | 10 | Does everything run, and does your link open? If the link doesn't open, this part earns 0. |

Each assignment has its own rubric page with the details. Read it before you start.

### Assignment 1: Conference Travel

You choose flights, lodging and team size for a conference, then adjust your plan when two people ask for more. ([Rubric](../01ConferenceTravelDecisionAnalysis/rubric.md))

- A clear decision, with your choices (decision variables) kept apart from prices and other inputs.
- Goals and limits tied to what your managers said, and each limit labeled hard or soft with a reason.
- Why you chose each value, and where you would stop on the tradeoff, using at least two numbers from the chart.
- Two realistic requests, one of them from your own industry, and what you gave up for them.
- A summary of 150 to 300 words that starts with what you want your managers to do.

**Easy to miss:** your managers never gave you numbers for quality or distance. You have to pick them and defend them.

### Assignment 2: Resource Allocation

You divide a limited resource, such as money or hours, across five options in your own field, then test how much you can trust the answer. ([Rubric](../02ResourceAllocationSensitivity/rubric.md))

- One resource, exactly five options, and data you checked yourself.
- Three numbers you aren't sure about, with a specific reason for each.
- Why the model chose this split, and which number matters most, with proof from the chart.
- A what-if that could really happen, a check of your own, and whether your plan is robust or fragile.
- What your manager's change costs.
- A summary of 200 to 400 words that starts with what to do and explains both charts.

**Easy to miss:** don't use conference travel as your topic.

### Midterm Project

This is a larger version of Assignment 2, with more options, three constraints and two changes of mind. ([Rubric](../Midterm-Project/midterm_rubric.docx))

- A dataset with 8 to 10 options in three categories.
- A model with all three constraints: a total budget, a minimum for each category and a cap on any one option.
- The status read after every run. "Infeasible" means no plan follows all your rules, so don't explain it as if it were an answer.
- Two alternatives that are nearly as good as the best solution, and why someone might prefer each.
- Five inputs tested at both 20% and 40%, up and down.
- Two different kinds of stakeholder change: one new constraint, and one change to the goal or scope.
- An extreme test, a what-if, a check of your own, and whether your plan is robust or fragile.
- An executive summary of 400 to 700 words in six short sections that mentions at least two of your charts.

**Easy to miss:** three charts are required, and the notebook draws them for you: the best plan, the sensitivity summary and the comparison of all three plans. Your job is to explain them. Don't reuse a topic from Assignment 1 or 2.

### Assignment 3: Logical Policy Mapping

You turn the rules of a workplace you know into exact IF-THEN statements and find where they collide. This assignment is almost all thinking and writing. ([Rubric](../03LogicalPolicyMapping/rubric.md))

- Who decides, why it matters, and 5 to 8 real yes-or-no decisions.
- 6 to 8 IF-THEN rules that someone else could follow without asking you.
- The right type for each rule, with a reason.
- What the policy stack shows: the most and least limited decisions, and a rule that might be missing.
- Two or three rules that collide, how it happens, and which one you would change first.
- One real thing you would now ask about a rule at work.

**Easy to miss:** replace every theater example in the lists and the table with your own.

### Assignment 4: Scheduling

You schedule people across 6 to 8 time periods, then respond to one change. ([Rubric](../04SchedulingInYourDomain/rubric.md))

- What is being scheduled, who decides, and realistic demand and pay that you checked.
- When people start, the hardest period to cover, and why some periods have extra people.
- What better service costs, and when it is worth it.
- One requested change, compared before and after.
- A summary of 150 to 300 words that starts with what to do and mentions a chart.

**Easy to miss:** end your summary with one way scheduling differs from dividing up a budget. Don't reuse a topic from another assignment.

### Final Project

You solve a recurring decision in your own field and brief a vice president on it. The notebook and slides are graded as one part, and your live presentation as another. ([Rubric](../Final-Project/rubric.md))

- All seven sections, starting with why this decision calls for prescriptive analytics.
- A model with at least two real business rules and at least one yes-or-no or whole-number decision.
- Three inputs tested at 20% up and down, and how confident the vice president should be.
- How the recommendation plays out over time.
- An honest account of where the model oversimplifies.
- A specific recommendation with a first step.
- 5 to 8 slides, each with a headline that makes a claim, such as "Costs spike if demand rises 20%."

**Easy to miss:** present only your slides, lead with the recommendation and avoid technical terms. Don't reuse a topic from any earlier assignment.

## Submission checklist

Check these every time, before you submit:

- [ ] My work is in the correct folder, spelled exactly as the table says.
- [ ] The folder has a file named `README.md`, and every section is filled in.
- [ ] Someone outside this class could read my README and understand what I did and what I found.
- [ ] My notebook is named `notebook.ipynb`, and I opened it on GitHub to check that my answers and charts are there.
- [ ] I searched my notebook for `TODO`, and none are left in my answers or the code. The instructions may still mention it.
- [ ] I ran the whole notebook from a clean start with no errors.
- [ ] My repository's front page has a row for this assignment, and its link works.
- [ ] The folder link opens in a private window.
- [ ] I submitted the link to the folder, not to my profile, the whole repository or Google Colab.

## If something goes wrong

| What you see | How to fix it |
| --- | --- |
| The link shows a 404 page in a private window | Your repository is probably private. Open the repository, click **Settings**, scroll to the **Danger Zone** and change the visibility to public. If it is already public, copy the link again from the folder page. |
| My Colab changes are gone | You were probably working in the original instead of your copy. Look for your copy at [drive.google.com](https://drive.google.com) in the **Colab Notebooks** folder. If it isn't there, open the assignment again and click **Copy to Drive** first. |
| Colab says something like "name is not defined" | An earlier cell hasn't run. Choose **Runtime > Run all**. |
| Colab shows a different red error | Copy the whole message into an AI assistant and ask what it means and how to fix it. |
| My charts are missing on GitHub | Run the whole notebook in Colab, download it again and upload the new file. |
| GitHub says "Invalid Notebook" or can't show my notebook | Reload the page first. If that doesn't help, download the notebook from Colab again and upload the new file. If it still fails, email your instructor the folder link. |
| I need to replace a file I already uploaded | Upload the new file with exactly the same name into the same folder. It replaces the old one. |
| My file is named `notebook (1).ipynb` or `notebook.ipynb.txt` | Rename it on your computer to `notebook.ipynb` and upload it again. |
| My file is outside the folder | Open the folder first, then upload the file again. Then open the misplaced copy and delete it from its menu. |
| My change disappeared | You may have saved it to a new branch. Use the branch menu above the file list to find it. Switch back to `main`, make the change again and choose to commit directly to `main`. |
| My image is broken | Check that the image is in the same folder as the README and that the names match exactly, including capital letters and `.png` or `.jpg`. |
| My README doesn't appear below the files | The file must be named `README.md`. A Word document or a file named `README.md.docx` won't work. |
| My headings show `#` signs | Put a space after the `#`, as in `## Results`, and leave a blank line above it. |
| My file won't upload | Files uploaded in the browser can be up to 25 MB each. Ask your instructor if yours is larger. |

Still stuck? Email your instructor the link to your repository and a screenshot of what you see.
