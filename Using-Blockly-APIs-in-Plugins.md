:interrobang: Needs Review :interrobang: 

* :grey_question: If you can override public functions (not sure on that one) would it be worth it to give each annotation a separate "calling" and "overriding" section? I'm too tired to determine whether that would be overkill or not hehe
  - :octopus: I didn't go that far, but did add a note on calling and overriding on each annotation.

* :grey_question: How do you guys feel about protected properties that have public getters/setters? For example field [validator](https://github.com/google/blockly/blob/master/core/field.js#L54). Should plugin devs prioritize using the getters/setters? Or does it not really matter?
  - :octopus: Added to FAQ
 
* :grey_exclamation: It might also be nice to include a note about functions that don't have annotations (default public) in case people run into them.
  - :octopus: Added a wishy-washy answer here.

* :grey_exclamation: Oh and on that note! Maybe a link to core blockly as well? https://github.com/google/blockly/tree/master/core Although that might overwhelm people haha
  - :octopus: I think by the time they get to this page they know where the core code is.

* :dolphin: lgtm, not sure if it is worth it to mention/link to where people can find information on preferred usage for deprecated code.
  - :octopus: Added

* :kangaroo: I think we should call out more scenarios where @protected is okay to use, the renderer situation (ie: subclass) I think is what most people are familiar with when they think of @protected visibility, but how about a block definition or a block extension, I think you should be able to access @protected properties there, as your "context" is similar to that of a subclass.
  - :octopus: Added at the top, and referenced throughout.

* :grey_exclamation: Looks great! All of my questions are covered now. I especially like the new "this thing doesn't have any annotation" sections :D 

***


# Introduction
This page describes best practices for calling functions and accessing properties in core Blockly.

## Visibility
We use Closure compiler [annotations to mark visibility](https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler#visibility-checks) in the core library as `public`, `package`, `protected`, `private`, or `deprecated`.

All `public`, `package`, and `protected` members are documented in the [References](https://developers.google.com/blockly/reference/js) section of the Blockly website. You can also check visibility by reading the comments in the code.

:star: While JavaScript does not enforce these visibility annotations, you should avoid accessing anything that is not `public`. The Blockly team does not guarantee stability of non-public properties and functions between releases.

## Subclassing and extending

Blockly has multiple paradigms for adding functionality, including:
- Subclasses (e.g. creating a new renderer)
- Mixins (e.g. adding a block extension or mutator)
- Block definitions (e.g. procedure block definitions)

For the purposes of this document, all three cases are equivalent to subclassing.

## The annotations

### public
Anything marked `public` is part of our public API. 

We try to not change our public API frequently or without good reason and warning. The exception: we may make an API public in the Q1 release and modify it in the Q2 release in response to early feedback. After that you may consider a public function or property stable.

Public functions may be called from anywhere, and overridden in subclasses as long as the signature does not change.

### package
Package functions and properties are intended to be used within the core library, but not externally. We do not guarantee stability of anything marked `@package`. This means that the type, meaning, name, or function signature of anything marked `@package` may change without warning.

Package functions may be called from anywhere, and overridden in subclasses as long as the signature does not change.

### protected
Protected functions and properties may only be accessed by the defining class or a subclass. 

Subclasses are allowed to override protected functions and properties, without changing type signatures.

For instance, a custom renderer that extends the base renderer class may access its protected properties.

In each case you should make sure you understand how the function or property is used in the rest of the code.

### private
These can only be accessed by code in the same file as the definition. Directly accessing these properties may result in undefined behaviour.

Subclasses are not allowed to override private functions and properties.

Blockly uses an `underscore_` at the end of private properties and functions. 

:star: In rare cases private functions were used so widely that they became public, but without name changes. For example, [`Blockly.bindEventWithChecks_`](https://github.com/google/blockly/blob/096d1c46c5066cfa7e59db3b41405b7e854b95d0/core/blockly.js#L455) is public.

### deprecated
Anything marked `@deprecated` should not be used. Most deprecations include directions on the preferred code, either in a console warning or JSDoc.

## FAQs
### What if the function I want to use isn't public?

File a [feature request](https://github.com/google/blockly/issues/new?assignees=&labels=type%3A+feature+request%2C+triage&template=feature_request.md) on core Blockly. Include a description of your use case and a statement of what you would like us to make public.

We will use the feature to request to discuss whether to make it public, or whether there are other ways for you to get the same information.

If we decide to make it public, either you or the Blockly team will make the appropriate change, and it will go live in the next quarterly Blockly release.

If you choose to use a non-public member in your plugin, consider marking your plugin as a beta and include the information in your `README`.

### What about monkeypatching?

:arrow_right: Read up on [monkeypatching](https://en.wikipedia.org/wiki/Monkey_patch#Applications).

Monkeypatching in a published plugin is unsafe, because your code may interact poorly with any other plugin that monkeypatches the same code. For this reason we **strongly** recommend against monkeypatching in third party plugins, and will not accept it in first party plugins.

### Can I override public functions?

When subclassing: yes. Otherwise: no, that's monkeypatching.

### Can I override package functions?

When subclassing: yes. Otherwise: no, that's monkeypatching.

### When can I access properties directly? When should I use a getter or a setter?

If we publish a getter or a setter, please use that instead of directly accessing the property. If the property is not public,  definitely use getters and setters.

:star: Consistent usage of getters and setters in plugins gives us flexibility to make changes in core Blockly without breaking published code.

### What if this property doesn't have an annotation?

By default it's public, but please drop us a line in case we want to put a getter/setter pair in place for you.

### What if this function doesn't have an annotation?

It's public by default.

### What if I'm still not sure?

Ask a question on the [forum](https://groups.google.com/forum/#!forum/blockly) and we'll get back to you, generally within a business day.