
This repository contains a few different categories of projects. This page is meant to help you understand where the different categories live, and what each project in a category might contain.

### Codelabs
Codelabs are interactive tutorials that are written in markdown syntax and published at [blocklycodelabs.dev](https://blocklycodelabs.dev). Codelabs utilize a mix of natural language, code samples, and screenshots to create a more interesting tutorial experience. The target user is following along and running the code as they read.

![](images/repository-structure/Codelab.png)

The [codelabs directory](https://github.com/google/blockly-samples/blob/master/codelabs) has a [template](https://github.com/google/blockly-samples/blob/master/codelabs/template.md) and one folder per codelab. Each codelab's folder contains the codelab's markdown file, and all of the codelab's assets (pngs, gifs, etc).

### Examples
Examples are self-contained sample projects demonstrating techniques to include and extend the Blockly library. They usually consist of a demo web page, and some supporting code. While Codelabs walk you through building something step-by-step, Examples show you a finished product, and allow you to explore it at your own pace.

![](images/repository-structure/Example.png)

Example code is meant to be extremely well-commented so that it is easy to copy. The target user may be reading the code, running it locally, or copying code snippets.

The [examples directory](https://github.com/google/blockly-samples/tree/master/examples) has one folder per example. Each example can be run with `npm install && npm run start`, and has a `README.md` file with additional context or instructions.

### Plugins
Plugins are self-contained pieces of code that add functionality to Blockly. Plugins can add fields, define themes, create renderers, and much more. The target user is a developer who finds and uses the plugin through npm. Plugins defined in this repository are *first-party* plugins, which means that they are supported by the Blockly team.

![](images/repository-structure/Plugin.png)

The [plugins directory](https://github.com/google/blockly-samples/tree/master/plugins) has one folder per plugin. Each plugin has a `src` directory, where the code is contained, and a `test` directory, where a demo page lives. They also contain a `README.md` file, which gives developers information about what the plugin does, and how to use it.

## Talk

:grey_question: I added some pictures, how do you feel about them? I'm not sure if they work. --Beka
