# NativeView and NativeAjax

Backbone is very loosely coupled to jQuery, making it simple to override a few key functions in Backbone.View and Backbone.ajax to allow your Exoskeleton project to be used without jQuery at all.

There are a few ways of doing this. We'll focus on [Backbone.NativeView](https://github.com/akre54/Backbone.NativeView) and [Backbone.NativeAjax](https://github.com/akre54/Backbone.NativeAjax).

# Getting the dependencies

For starters, you're going to want to bring NativeView and NativeAjax into your project. This will likely involve a package manager like bower or npm, or simply downloading the scripts to a publicly-accessible `libraries` folder. For our purposes, let's grab NativeView and NativeAjax with bower.

`bower install --save backbone.nativeajax backbone.nativeview`

# Add dependencies to the page

The simplest way is simply to add the files using `<script>` tags in your html file:

```js
<script src="bower_components/exoskeleton/exoskeleton.js">
<script src="bower_components/backbone.nativeview/backbone.nativeview.js">
<script src="bower_components/backbone.nativeajax/backbone.nativeajax.js">

<script type="text/javascript">
  console.log(Backbone.NativeView);
  console.log(Backbone.ajax);
  Backbone.View = Backbone.NativeView;
</script>
```

If you are using AMD / requirejs it will look something like this in your main file:

```js
define(['exoskeleton', 'backbone.nativeview', 'backbone.nativeajax'], function(Backbone, NativeView, NativeAjax) {
  Backbone.View = NativeView;
  Backbone.ajax = NativeAjax;
});
```

Finally, if you are using a commonjs-based build system (like browserify or webpack), you'll add them like this:

```js
var Backbone = require('exoskeleton');
require('backbone.nativeview');
Backbone.View = Backbone.NativeView;
Backbone.ajax = require('backbone.nativeajax');
```

If using Browserify, note that `Backbone.NativeView` requires `backbone` instantly upon instantiation. This becomes problematic as Exoskeleton is our chosen replacement for anything Backbone-related, and we haven't got an interface to tell `NativeView` to use Exoskeleton. To get around this problem try using a transform such as `Aliasify` to swap the reference from `backbone` to `exoskeleton`. Example usage is shown below:

```
bundle.transform('aliasify', {
    aliases: {
        'backbone': 'exoskeleton'
    },
    global: true, // Important so Aliasify will run on dependencies as well as your source files.
    verbose: true
});
```