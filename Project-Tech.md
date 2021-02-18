On this page you can see all information, homework and assignments of the Project Tech course.

***

# Week 2
In this second week I read some articles on how to make a good [`readme.md`](https://github.com/pmvdbijl7/matching-app/blob/main/README.md) for my project. For this I put the main topics applicable to my project in the [`readme.md`](https://github.com/pmvdbijl7/matching-app/blob/main/README.md) along with some badges to give information about the version numbers of packages I use for my project, or to give information about the commit activity of the repository.
Then I started creating a Git strategy to indicate how I write my commit messages and whether I use branches and issues.
I also started coding the pages that I ultimately need for my features.

## Git Strategy
With the Git strategy in this repository, I'm going to create seperate branches each time I want to commit a bug or a feature. In addition, I will also create a "develop" branch to which I will pull all commits from the separate branches. At the beginning of each week on Monday, I will merge the develop branch with the main branch when I am satisfied with the changes/additions made.

To make it clear how I want commit messages to be written in this repository, I have set a few rules:
1. [Separate subject form body with a blank line](https://github.com/pmvdbijl7/matching-app/wiki/Project-Tech#separate-subject-from-body-with-a-blank-line)
2. [Limit the subject line to 50 characters](https://github.com/pmvdbijl7/matching-app/wiki/Project-Tech#limit-the-subject-line-to-50-characters)
3. [Capitalize the subject line](https://github.com/pmvdbijl7/matching-app/wiki/Project-Tech#capitalize-the-subject-line)
4. [Do not end the subject line with a period](https://github.com/pmvdbijl7/matching-app/wiki/Project-Tech#do-not-end-the-subject-line-with-a-period)
5. [Use the imperative mood in the subject line](https://github.com/pmvdbijl7/matching-app/wiki/Project-Tech#use-the-imperative-mood-in-the-subject-line)
6. [Wrap the body at 72 characters](https://github.com/pmvdbijl7/matching-app/wiki/Project-Tech#wrap-the-body-at-72-characters)
7. [Use the body to explain _what_ and _why_ vs. _how_](https://github.com/pmvdbijl7/matching-app/wiki/Project-Tech#use-the-body-to-explain-what-and-why-vs-how)

### Separate subject from body with a blank line
First of all, it is not always necessary to add a body to a commit. Sometimes a single line is fine, especially when the change is so simple that no further explanation is necessary. But if a commit could use a little more explanation, you should write a body. If you do this, you should do that by leaving a blank line between the subject and the body.
```text
Fixed bug issue post request

The command line indicated that there was a problem posting data from
the profile form to the database. There was an error in the post request
from the profile page. This was fixed by rewriting it.
```

### Limit the subject line to 50 characters
To keep subject lines legible and clear, you have to stick to a maximum of 50 characters per subject line. Beside that it also forces you to think for a moment about the most concise way to explain what's going on. If you want to provide more information about the commit, you can put it in the body.

### Capitalize the subject line
Begin all subject lines with a capital letter. For example:
```text
Update README.md
Initial commit
Fixed bug issue post request
```

### Do not end the subject line with a period
Trailing punctuation is unnecessary in subject lines. Besides, space is precious when you’re trying to keep them to 50 chars or less. So no dots, question marks, exclamation marks, etc. at the end of your subject!

### Use the imperative mood in the subject line
_Imperative mood_ just means "spoken or written as if giving a command or instruction". For example:
```text
Add post request function
Delete profile page
Update header partial
```

### Wrap the body at 72 characters
Git never wraps text automatically. When you write the body of a commit message, you must mind its right margin, and wrap text manually.

The recommendation is to do this at 72 characters, so that Git has plenty of room to indent text while still keeping everything under 80 characters overall.

### Use the body to explain what and why vs. how
The title says it all, use the body to explain what and why you did something or how you did it. This depends on what you have in your subject. With this, make sure your body is the opposite of the subject so that you can explain the commit as much as possible. Of course you try to keep this as short as possible.

***

# Week 1
In the first week I determined my concept and target audience and I started doing a little bit of research by creating a few job stories to eventually have some clear requirements.

## Concept and Target Audience
The concept I will be developing during this project is a matching app that allows users to match with other users based on movies/series interests. People usually like to talk to other people about the movies and series they are watching so that they can express their opinions/feelings. The target audience I focus on here are people who watch movies and series every week.

## Job stories
* **When** I register for the matching app, **I want to** be able to specify my genre preferences and favorite movies and series, **so I can** match right away with people who have the same preferences.
* **When** I have matched with someone, **I want to** be able to chat with them immediately, **so I can** talk to them about the movies and series we have watched.
* **When** I am looking for people to match with, **I want to** be able to apply filters, **so I can** match with people based on my preferences.
* **When** I want to change my profile information, **I want to** be able to do this easily and quickly, **so I can** show people the correct information when they visit my profile.
* **When** I see someone I'd like to chat with, **I want to** be able to like them, **so I can** indicate that I would like to talk to them.

### The job story I will develop further:
**When** I want to change my profile information, **I want to** be able to do this easily and quickly, **so I can** show people the correct information when they visit my profile.

## Requirements List
Users must be able to:
1. Change their profile picture
2. Edit their general information
3. Update their genre preferences
4. Update their favorite movies and series
5. Save their changes easily and quickly

## Wireframe
I created roughly sketches of some wireframes to indicate how the interface should look.  
  
<img src=./images/edit_profile.jpg alt="Wireframe of edit profile screen" width="300" />
<img src=./images/profile_preview.jpg alt="Wireframe of edit profile profile screen" width="300" />