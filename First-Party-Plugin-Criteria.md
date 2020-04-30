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

* :octopus: To me, the page on [adding a plugin](https://github.com/google/blockly-samples/wiki/Adding-A-Plugin) is for the advertisement and welcome, while this is a short list to easily refer back to. I'll rework that page and ping you for a review on it when it's ready.

* :grey_exclamation: Ok that makes sense. I see how the [adding a plugin](https://github.com/google/blockly-samples/wiki/Adding-A-Plugin) page is a better landing spot because if people think "I want to add a plugin to blockly!" that's probably where they'll head first. But I still wonder about what would be the best content for this page to include, in the interest of keeping the wiki DRY.

   If I'm trying to imagine a good path for the reader to take through this wiki, my first instinct is something like:

   [Add a Plugin](https://github.com/google/blockly-samples/wiki/Adding-A-Plugin) -> [Writing a Feature Request](https://github.com/google/blockly-samples/wiki/How-to-Write-a-Good-Issue#star2-feature-request) -> Plugin Criteria (here)
   
   In my mind the "Writing a Feature Request" page would cover feature requests in the abstract, meaning it can be used for plugins as well as codelabs and examples.

   Then the "Plugin Criteria" page would cover both criteria for the idea and criteria for the plugin code.

   I think that configuration works pretty well because both of the sub-pages are useful in other places. In a way I kinda of think of different pages like functions -- like we're trying to optimize for "doc reuse" (is that weird? lol)

   So how do you feel about that path? Do you feel like reorganizing these pages to keep them a bit DRYer would be worth it? Or is it something to save for "maybe laterz"?

- :octopus: I moved this content to the Adding a plugin page, and structured the introduction of that according to your suggestions above. If that structure works, I'll delete this page and always link to the header over there instead.

- :grey_exclamation: I think that structure absolutely works! I vote we ~kill~ gently lay this page to rest ( :stuck_out_tongue:  ) and stick with that one.