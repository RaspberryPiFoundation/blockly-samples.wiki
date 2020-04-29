This page is meant to help plan how the wiki will be set up and organized. It is not meant to stick around forever, but be around temporarily until a minimum viable wiki is completed.

### CONTRIBUTING Research
* https://github.com/toggl/toggl-button/blob/master/.github/CONTRIBUTING.md and https://github.com/toggl/toggl-button/wiki/Adding-new-integrations
   * I think this may be good resources because the toggl-button repo is also essentially a collection of plugins.
   * The difference is they're pretty much like "all commers are welcome!" where this repo wants to be a little more selective.
   * I like how the tutorial walks you through all the steps for creating a new integration. I'm not sure if that's necessary, or even possible given how different plugins here may be. But I do think it's interesting that it worked for them.
* https://docs.readthedocs.io/en/stable/contribute.html
   * They're [Contributing to Developement](https://docs.readthedocs.io/en/stable/contribute.html#contributing-to-development) section is very friendly and to-the-point.
   * They're [issue triage](https://docs.readthedocs.io/en/stable/contribute.html#initial-triage) documentation is also clear and helpful.
   * I like how they reference [contribution-guide.org](http://www.contribution-guide.org/#contributing-changes).
* https://github.com/microsoft/calculator/blob/master/CONTRIBUTING.md
   * I feel like this one is a bit boring, it doesn't make me want to contribute.
   * It does include lots of the important information I need though: where to find issues, how to get started, what the PR process will be like.
* https://www.writethedocs.org/guide/contributing/
   * This definitely has a tone that I like, but it feels a little bit disorganized.
   * When reading this I wonder: where is your repo? how do I find stuff to work on? I don't feel like I'm ready to contribute.
* https://github.com/atom/atom/blob/master/CONTRIBUTING.md
   * I think this guide is really good and thorough!
   * I don't appreciate how much detail they go into about submitting issues. I feel like your issue template should contain all the info a person needs to submit one. If it doesn't, you might be asking a bit much.
   * I'm am not in favor of fancy commit messages. I think that people should focus on writing a good PR rather than spending time on long commit messages. But I could be wrong here.
* https://github.com/rails/rails/blob/master/CONTRIBUTING.md
   * I am personally not a fan of this guide. The bolded questions about "did you already do x" seem a bit abbrasive.
   * I think that they may have gone a bit bullet happy. I know... I'm writing a giant bullet-list right now, but this is for planning, not trying to welcome new peeps. I feel like having everything be a bullet made reading it feel abrupt.
   * :octopus: I agree, this one is much less friendly. Not the tone that we want to strike. --Rachel

## Process for writing pages

Draft->needs review->draft->needs review->published

For draft pages, put an "under construction" section in at the top (:warning: :construction: This page is under construction! :construction: :warning:) and use a horizontal rule to separate it from the rest of the page.  You can also add comments there on what needs work.

For needs review pages, put a "needs review" section in at the top (:interrobang: Needs review :interrobang:)and use a horizontal rule to separate it from the rest of the page.  You can also add comments there on what needs review.

For broader discussion, add a horizontal rule and a "Talk" header under the main content of the page.

We will likely need more process but this is a start.

## Pages we need
### Published
(These pages may still be edited, but are ready for general consumption.)


### In review/ready for review
- [First Party Plugin Criteria](https://github.com/google/blockly-samples/wiki/First-Party-Plugin-Criteria)
- [Plugin Publishing](https://github.com/google/blockly-samples/wiki/Plugin-Publishing)
- [Repository Structure](https://github.com/google/blockly-samples/wiki/Repository-Structure)

### In progress
- Adding a Plugin

### Ready to be written/Needs work
- [Overview of issue labels](https://github.com/google/blockly-samples/wiki/Finding-a-Good-Issue:-Labels)
  - Needs addition of status: discussion and status: implementation
- How to write a good bug
  - Can + should borrow liberally from other open source projects
  - :grey_question: I'm not sure if this needs a page or not. My thinking goes: If people are reporting a bug, most likely they're going to go straight to the issue template. So your issue template should include everything they need to know to write a good bug. This could be influenced by my personal experience, I rarely read wiki pages on how to write good bugs haha. --Beka
  - :octopus: I want to include it, and possibly borrow from it or reference it in `CONTRIBUTING.md`. It's a pretty common thing to have, and helps keep the template slimmer. Having it written down especially helps if we're trying to explain why a given bug report is not helpful enough.  Same logic for the good pull requests.  --Rachel
  - :grey_exclamation: Sounds good! I like your point about being able to reference it, I hadn't thought about it from that angle. --Beka
  - :grey_exclamation: I'll take this one!
- How to write a good PR
  - Can + should borrow liberally from other open source projects
- Review process description
  - Can possibly merge with "how to write a good PR"
- Compatibility for plugins
  - Should work on all major browsers
  - Use browserslist section in package.json
- Guidelines on using Blockly APIs
  - Don't use private or package functions
  - If you need a private API, discuss it with the Blockly team + list private APIs used in your README
  - :grey_question: Do you think this should be combined with the styleguide? Or separate? I think both would work well. --Beka
  - :octopus: I think it should be separate, but possibly have a pointer to it in the style guide. It will apply for all three sections (plugins, examples, and codelabs) instead of just plugins. --Rachel
  - :grey_exclamation: Makes sense :D I think that's a good plan, and a good separation of responsibilities. --Beka


### Needs decisions from Blockly team
- What is a codelab?
- Codelab style guide
- What is an example?
- Example style guide
- First-party vs third-party plugins
- How to write and run tests for plugins
- Style guide for plugins
- [Plugin naming convention](https://github.com/google/blockly-samples/wiki/Plugin-Naming-Conventions)

## Talk

:octopus: is Rachel

:grey_exclamation: and :grey_question: are Beka

:kangaroo: is Sam

