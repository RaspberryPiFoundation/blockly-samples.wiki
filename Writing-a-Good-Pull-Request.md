:warning: :construction: This page is under construction! :construction: :warning:

---

Pull requests are like life blood of a repository, they keep everything healthy and moving. Consequently, if the flow of PRs gets stopped up that can be bad. This page details how to create a PR that is complete and easy to review, which makes it more likely that your PR will get merged!

What follows are a few steps you can take to make sure you create the best PR possible.
1. Communicate
2. Get Set Up
3. Keep it Small
4. Keep it Clean
5. Test your Change
6. Communicate (pt2)

### Communicate

Before you jump in and start writing code, it's helpful to communicate with the core team so they know what you're interested in.

If there is an issue you are interested in, which is in your [jurisdiction](https://github.com/google/blockly-samples/wiki/Finding-a-Good-Issue:-Labels#jurisdiction) and has the correct [status](https://github.com/google/blockly-samples/wiki/Finding-a-Good-Issue:-Labels#status), the communication is simple! Just put a comment on the issue saying you're going to start to work on it. This makes sure that we don't have multiple people working on the same thing.

Alternatively, if you have an idea which is not covered by an issue, please [write one up](https://github.com/google/blockly-samples/wiki/How-to-Write-a-Good-Issue) before you begin work. This gives the team a chance to discuss how best to build out the change *before* you start building. So it will save you work in the long run.

### Get Set Up

If you've contributed to a GitHub repository before, the process for getting set up will be familiar to you. It's important to note that in this repo we work off of the **master** branch. This is different than the [Blockly core repo](https://github.com/google/blockly), where work is done off of develop.

If you haven't contributed to a GitHub project before, you can use these steps to get started:
1. **Fork and clone the blockly-samples repository.** GitHub has a wonderful tutorial about [forking a repo](https://help.github.com/en/github/getting-started-with-github/fork-a-repo#fork-an-example-repository). To apply it to blockly-samples, just replace every instance **octocat/Spoon-Knife** with **google/blockly-samples**.
2. **Sync your fork with this repo.** GitHub provides a tutorial for [syncing a fork](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork) as well.
3. **Create a new branch** by running the below command in a terminal. The name should help you remember what you're working on.
   ```
   git checkout -b myBranchName
   ```
4. **Make your changes.** Be sure to follow the rest of the recommendations in this doc!
5. **Save your changes.** You can use the below commands to commit your work.
   ```
   git commit -am "My commit message"
   git push origin myBranchName
   ```

### Keep it Small

### Keep it Clean

### Test your Change

### Communicate