## Want to contribute? Please read this first.

### Issues
First things first, before creating a Github issue, explore the current issues first. The question you're asking or the problem you've encountered might've been brought up already before. If you see that little activity has been done to resolve the issue, feel free to comment on it! The main point is: _Don't make an issue that already exists_. 

If you see that no current issue addresses your concern, then time to make a new issue!

**When making a new issue:**
- **Use a clear, descriptive name**. Names like "Question", "This doesn't work", are not good enough. It's okay if it is of considerable length as long as it distinguishes what the problem is. A good example is "Pressing 'Cancel' on calendar event page might take you to the wrong page" (see [#87](https://github.com/WhenIsBest/whenisbest/issues/87)).
- **Describe the problem in detail**. Sometimes the name itself can be self-explanatory of what the problem is. Other times the problem can still be vague. Regardless of the name, it's still good to tell us _how_ and _where_ this problem occurs. _Pictures_ can also be helpful in visualizing the problem. 
- **Use labels**. Using labels help us determine what kind of a problem the issue addresses and _who should fix it_. The most important labels are _back-end_ and _user interface_, though the other ones are certainly helpful too. 

### Branches
**Do not work on the master branch. Do not work on the master branch. Do not work on the master branch.**

This applies to all edits but _especially for code_. Go ahead and make a branch if you want to edit/add/delete something. Use **short, descriptive name** for a branch. The name should be describing what you are working on. For example, "user_interface", "calendar".   
 
### Commits
First of all, 100% of your commits should be in a branch. The only times anyone is allowed to commit directly to master is if they are a collaborator of whenisbest _and_ they are updating simple documents like README.md and other _text-only/non-code_ documents. But to be safe, **always commit on a branch!!**

**When committing:**
- **Reference the issue.** Don't go rouge when making commits. Make sure that you're changing/resolving a problem that's already been brought up or else we won't know what you were trying to change. Your commit message should begin with the issue number. Examples: _"#87: ...", "Fixes #87: ...", "For #87: ..."_, etc. For more information about referencing issues through a commit see [Closing issues using keywords](https://help.github.com/articles/closing-issues-using-keywords/). 
- **Write descriptive commit message.** Your commit message shouldn't be something like, _"Yay! It works."_ What works? Please take the time to explain concisely and precisely to us what changes you've made. Example of good commit message: _"Issue #20: Add headers to edit/create group pages"_.
- **Don't commit _too_ often.** This is just good practice in general. Don't commit after you've changed only one line when you actually have 100 lines to change. Commit when _significant steps_ have been taken to resolve your problem. 
- **Commit wisely.** Test, test, test before you commit. Don't commit something that doesn't work or that breaks everything.

### Pull Requests
This is the step you do when you want your changes in your branch to merge with the master branch. Pull requests allow us to review the changes you've made and to see which issues you've resolved.

**When making a pull request:**
- **Fix something.** The only time you should be making a pull request is if you've fixed an issue of even multiple issues. Don't submit a pull request of unfinished work 
- **Reference the issue.** Like commits, please reference the issue(s) that you're fixing in your pull request name as well as a general descriptive title of what you've changed.
- **Description.** If you've followed the commits guidelines above, writing a description is almost unnecessary because the commits will already tell us the changes you've made. You can still write a description if you want though!

### Code
As of right now, we don't have a specific style of code that everyone is required to use. Maybe we'll have something like that in the future (stay tuned!). In general though, please stay organized, clean, and **comment your code**!! 
