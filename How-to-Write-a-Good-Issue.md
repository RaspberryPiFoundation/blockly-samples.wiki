:interrobang: Needs review :interrobang:

TODO: Add links to example & codelab guidelines once they exist.

#### Note for Reviewers
:grey_exclamation: I feel like I might have gone a bit overboard. Do you feel like this page is too long?

:octopus: The section on searching for duplicates is essentially duplicated. I would move it up to the top, and say that it doesn't matter if you're writing a question, bug report, or feature request.

:grey_exclamation: Also I'm thinking about changing the title to "Writing a Good Issue". Thoughts?

:octopus: I like the current title better.

:octopus: I would move "gather evidence" above "solidify your reproduction" and add it to the numbered list of steps.

:octopus: I removed the section about memoirs that followed the instruction to be concise :slightly_smiling_face: 

:octopus: Add a link to the page on adding a plugin somewhere, and say that it details the process that happens when you make a feature request for a **new** plugin.

---

All great projects are built on user feedback. In the case of this repository we use GitHub issues to track feedback. This page details how to write an issue that is easy for a developer to read and respond to, which makes it more likely that your bug report/feature request will be adressed!

#### Contents
* [Questions]()
* [Bug Reports](https://github.com/google/blockly-samples/wiki/How-to-Write-a-Good-Issue#bug-bug-report)
* [Feature Requests](https://github.com/google/blockly-samples/wiki/How-to-Write-a-Good-Issue#star2-feature-request)

## :question: Question

We love hearing your questions! But GitHub issues aren't a very good medium for them. If you have a question, head over to our [developer forum](https://groups.google.com/forum/#!forum/blockly) instead. If you ask your question there you're more likely to get a timely and thorough response because it is filled with developers that have been using Blockly for years!

## :bug: Bug Report

So you think you've discovered a bug? Great! We love hearing bug reports because we want this project to be as stable as possible. Here are some steps you can follow to help your bug get fixed.

1. [Search for Duplicates](https://github.com/google/blockly-samples/wiki/How-to-Write-a-Good-Issue#search-for-duplicates)
2. [Solidify your Reproduction](https://github.com/google/blockly-samples/wiki/How-to-Write-a-Good-Issue#solidify-your-reproduction)
3. [Check the Cause](https://github.com/google/blockly-samples/wiki/How-to-Write-a-Good-Issue#check-the-cause)
4. [Write your Issue!](https://github.com/google/blockly-samples/wiki/How-to-Write-a-Good-Issue#write-your-issue)

### Search for Duplicates

If you've run into a bug, it's likely that someone else has found it as well. Before putting the effort into writing an issue, [do a search](https://github.com/google/blockly-samples/issues?q=is%3Aissue+mySearchHere) to see if someone else has reported it.

If you find a matching issue, give it a thumbs up :+1: or add a comment detailing how this bug is affecting you. If developers see that a bug has a high impact, it's more likely to get fixed.

### Solidify your Reproduction

A bug is only fixable if it is reproducible, so before you submit an issue, make sure you have a solid way of getting your bug to occur.

You should end up with a numbered list of steps that tell a developer how to reproduce the bug. For example:
1. Open X codelab.
2. Go to Y page.
3. Run Z example code.
4. Observe the bad behavior.

### Check the Cause

If you think your bug is related to plugins, be sure to check the cause before submitting your issue. Just because you're using Blockly plugins, it doesn't mean your bug is caused by those plugins. You may have stumbled upon a bug in Blockly itself! Try to reproduce your bug in the [playground](https://blockly-demo.appspot.com/static/tests/playground.html). If you can, go ahead and [submit your issue](https://github.com/google/blockly/issues/new/choose) in the Blockly Core repo.

### Gather Evidence

Generally, the more information your bug has, the better. Here are a few things you might want to provide:
* **Screenshots or Gifs** can be really helpful if a bug causes a visual problem.
* **Sample Code** is useful if a bug only affects certain kinds of blocks, or configurations of workspaces.
* **A Hosted Site** is great if you're having trouble reproducing your bug outside your specific environment.

### Write your Issue!

You should now be prepared to write your glorious bug report. Be sure to fill out all the sections of the [issue template](https://github.com/google/blockly-samples/issues/new?assignees=&labels=type%3A+bug%2C+triage&template=bug_report.md), even the ones that aren't detailed here. As you do, try your best to be **concise**!

Thank you for your interest in reporting a bug, and happy issue writing!

## :star2: Feature Request

Do you have an idea for a plugin, example, or codelab? Maybe there's already one you like, and you've come up with a way to improve it. If so then you've come to the right place! Here are steps to help you create a great feature request that gets a response.

1. [Search for Duplicates](https://github.com/google/blockly-samples/wiki/How-to-Write-a-Good-Issue#search-for-duplicates-1)
2. [Check the Requirements](https://github.com/google/blockly-samples/wiki/How-to-Write-a-Good-Issue#check-the-requirements)
3. [Gather your Thoughts](https://github.com/google/blockly-samples/wiki/How-to-Write-a-Good-Issue#gather-your-thoughts)
4. [Write your Issue!](https://github.com/google/blockly-samples/wiki/How-to-Write-a-Good-Issue#write-your-issue-1)

### Search for Duplicates

If you've had an idea for an improvement, someone else might have had the same idea as well. Before taking the time to flesh out a feature request, [do a search](https://github.com/google/blockly-samples/issues?q=is%3Aissue+mySearchHere) to see if anyone else has asked for something similar.

If you do find an issue you think matches, please give it a thumbs up :+1: or add a comment talking about how this feature would help your project. If developers see that a feature request is highly desirable, it's more likely to get worked on.

### Check the Requirements

We would *love* to allow every single idea to enter this repository! But sadly we're only human, so we have some guidelines in place about what kinds of requests we will pursue.

Here are the guidelines for each of the different categories of projects:
* [Plugin guidelines](https://github.com/google/blockly-samples/wiki/First-Party-Plugin-Criteria)
* **Example guidelines**
* **Codelab guidelines**

But these aren't hard and fast rules. They're just meant to give you an idea of what we're looking for before you put time into building your feature request.

If you're unsure whether something fits, try posting it on our [developer forums](https://groups.google.com/forum/#!forum/blockly). And remember, even if your idea doesn't get accepted, we would still love for you to build it as a third party plugin or tutorial!

### Gather your Thoughts

Your idea doesn't need to be 100% fleshed out with tinsel and diagrams before you go ahead and submit, but you should have a solid idea of what you're looking for. These are some good questions to ponder before you start to write:

* Why do I want this feature?
* Does this feature solve a problem?
* Who is the intended audience for this feature?
* Why does this feature serve them?
* What are some alternative options that could achieve the same thing?

Once you have those things figured out, you'll be most of the way to a good feature request!

### Write your Issue!

You should now be ready to write your wonderful feature request. Make sure to fill out all the sections of the [issue template](https://github.com/google/blockly-samples/issues/new?assignees=&labels=type%3A+feature+request%2C+triage&template=feature_request.md), even the ones we didn't discuss here. As you do, remember to be **concise**!

Thank you for your interest in submitting a feature request, and happy issue writing!
