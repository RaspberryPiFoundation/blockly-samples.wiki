:interrobang: Needs Review :interrobang: 

:grey_exclamation: This looks awesome! :boom: Final that.

***

The Blockly team uses [Lerna](https://lerna.js.org/) to manage versioning and publishing for all plugins. 

Each Monday a member of the Blockly team uses Lerna to check for changes in all published plugins, and republishes any that have changed. If you need a change to be published sooner, please note it on your pull request.

Plugins that are not ready for publishing should be marked `private` in their `package.json`. This may happen if a plugin relies on a not-yet-published change in [core Blockly](https://github.com/google/blockly). Core Blockly is published in the last week of each quarter (once every three months).