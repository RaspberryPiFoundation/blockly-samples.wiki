:interrobang: Needs Review :interrobang: 

* :octopus: review requested for both content and writing.

***


# Introduction
This page describes best practices for calling functions and accessing properties in core Blockly.

## Visibility
We use Closure compiler [annotations to mark visibility](https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler#visibility-checks) in the core library as `public`, `package`, `protected`, `private`, or `deprecated`.

All `public`, `package`, and `protected` members are documented in the [References](https://developers.google.com/blockly/reference/js) section of the Blockly website. You can also check visibility by reading the comments in the code.

:star: While JavaScript does not enforce these visibility annotations, you should avoid accessing anything that is not `public`. The Blockly team does not guarantee stability of non-public properties and functions between releases.

## The annotations

### public
Anything marked `public` is part of our public API. We try to not change our public API frequently or without good reason and warning. 

### package
Package functions and properties are intended to be used within the core library, but not externally. We do not guarantee stability of anything marked `@package`. This means that the type, meaning, name, or function signature of anything marked `@package` may change without warning.

### protected
Protected functions and properties may be used or overridden by subclasses of the class on which the property is defined.

For instance, a custom renderer that extends the base renderer class may access its protected properties.

### private
These can only be accessed by code in the same file as the definition. Directly accessing these properties may result in undefined behaviour.

Blockly uses an `underscore_` at the end of private properties and functions. 

:star: In rare cases private functions were used so widely that they became public, but without name changes.

### deprecated
Anything marked `@deprecated` should not be used. Most deprecations include directions on the preferred code.

## FAQs
### What if the function I want to use isn't public?

File a [feature request](https://github.com/google/blockly/issues/new?assignees=&labels=type%3A+feature+request%2C+triage&template=feature_request.md) on core Blockly. Include a description of your use case and a statement of what you would like us to make public.

We will use the feature to request to discuss whether to make it public, or whether there are other ways for you to get the same information.

If we decide to make it public, either you or the Blockly team will make the appropriate change, and it will go live in the next quarterly Blockly release.

If you choose to use a non-public member in your plugin, consider marking your plugin as a beta and include the information in your `README`.

### What about monkeypatching?

:arrow_right: Read up on [monkeypatching](https://en.wikipedia.org/wiki/Monkey_patch#Applications).

Monkeypatching in a published plugin is unsafe, because your code may interact poorly with any other plugin that monkeypatches the same code. For this reason we **strongly** recommend against monkeypatching in third party plugins, and will not accept it in first party plugins.

### Can I override protected properties?

Yes, although you should make sure you understand how they are used in the rest of the code.

### What if I'm still not sure?

Ask a question on the [forum](https://groups.google.com/forum/#!forum/blockly) and we'll get back to you, generally within a business day.