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