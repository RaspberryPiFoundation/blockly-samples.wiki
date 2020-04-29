:interrobang: Needs Review :interrobang: 

First party plugins are plugins that are published by the Blockly team under the `@blockly` scope on npm, while third party plugins are published and maintained independently.

They must meet these requirements:
- Works on all major platforms, unless granted an exemption by the Blockly team.
  - Chrome, Firefox, Safari, Edge
- Has an author who is willing to handle bugs for the first year.
- Does not monkeypatch Blockly.
- Has a clearly defined and documented API.
- Does not call private or package functions from Blockly core, unless granted an exemption by the Blockly team.
  - Overriding package functions on a subclass that you define is allowed.
- Has tests.

Confirming that all of these will be met is part of the discussion phase of plugin development, and must happen before creating the package on the `blockly-samples` repository.

Plugins that do not meet these criteria can still be published on npm as third party plugins and tagged with `blockly-plugin`.

***
### Talk

Needs work:
 - :octopus: Define "major platforms", probably with browserslist
 - :octopus: Add link to the "discussion phase", when the other page is written

- :grey_exclamation: I think page has a really good start! I like all of the information here and I think you've set out some good requirements. But I'm wondering if some of the information could be reorganized a bit.

  I think it would be good if this page acted like a little bit of an advertisement, something that tells people "hey here's what we're looking for: If you think you can provide it, let's talk!".

  In my mind there are kind of two levels of criteria. (1) Criteria for good ideas (2) Criteria for getting your plugin merged. But I'm not sure, you guys could be thinking something different.

   Criteria for a good idea might be things like: (a) The plugin is useful for a large set of projects (b) The plugin is targeted at educational projects (c) The plugin leverages existing Blockly APIs. Not all of them are necessary, but it seems like if an idea hits those targets it will be more likely to get accepted.

   Criteria for getting a plugin merged are a lot of the things you listed (a) Has a well documented and clearly defined API (b) Follows the styleguide and accesses function properly (c) Has an advocate who is willing to fix bugs and provide support (d) everything else you listed haha.
   
   My thinking is that this page is targeting someone who has an idea for a plugin. So I want them to be able to tell if their idea fits the expectations of this repo, and if they have the dedication to make something of high enough quality, as quickly as possible.

   I don't have any specific organization recommendations, these are just some of my thoughts. And they could definitely be overkill given we're just trying to create an MVW (minimum viable wiki) haha. What do you think?

:octopus: To me, the page on [adding a plugin](https://github.com/google/blockly-samples/wiki/Adding-A-Plugin) is for the advertisement and welcome, while this is a short list to easily refer back to. I'll rework that page and ping you for a review on it when it's ready.