:interrobang: Needs Review :interrobang: 

First party plugins are plugins that are published by the Blockly team under the `@blockly` scope on npm. They must meet these requirements:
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
Talk

Needs work:
 - :octopus: Define "major platforms", probably with browserslist
 - :octopus: Add link to the "discussion phase", when the other page is written