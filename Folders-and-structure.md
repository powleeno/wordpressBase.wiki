# 1) Folders and structure:


Sub-folder structure is consistent throughout **Wp-Base**’s main coding folders (`includes/`, `scripts/` and `scss/`). They all have: a `vendor/` folder, a `base/` folder and a `base` file.

As per tradition, `vendor/` stores code provided by 3rd parties.

`base/` (note the folder implying slash) stores code concerning the theme being developed. This either in the form of code written ad hoc or of specific settings.

`base` (note no slash, therefore file) manages, triggers or ties together what is being kept in `vendor/` and `base/`.

## 1.1) scss/
 
**Wp-Base** targets development with **SCSS** and **Compass** under **PhpStorm**. Upon compilation, all .scss files will be compiled into `css/base.css`, and that is the only stylesheet which is being passed to Wordpress. Still, it’s in `scss/` that all the styles are edited. For all practical purposes, when compilation is configured and working `css/` is transparent.

> **Note:** how **SCSS** or **Compass** work is beyond the scope of this documentation; so is how to setup **PhpStorm** to use them.

### 1.1.1) scss/vendor/ 

In `scc/vendor/` is located (foremost) **Foundation**.

For other scripts or components by 3rd parties .scss files have been placed here also, in sub-folders adequately named. Some of them required conversion from .css to .scss. (If you find .css files lying around in vendor folders anywhere in **Wp-Base** it is because they haven’t been deemed editable.)

### 1.1.2) scss/base/

Entirely customizable, out of the box it is structured thusly (by order of inclusion):

* `scss/base/_variables.scss` for variables,
* `scss/base/_helpers.scss` for classes commonly used (some are there by default),
* `scss/base/_mixins.scss` for mixins (some are there by default),
* `scss/base/_styles.scss` for actual style building.

### 1.1.3) scss/base.scss
 
This file controls the inclusion of the other .scss files into the compilation process. To include them uncomment them accordingly; if you’re not use them keep them commented to maintain `css/base.css` as light as possible.

`scss/foundation/` has a similar internal mechanism: `scss/foundation/_components.scss` controls the inclusion of the framework’s components. This used to be done directly in `scss/base.scss`, but it became messy to my taste, so I broke it down.

`scss/base/` styles are included last in `scss/base.scss`, enabling overriding 3rd party styles without editing the original files. Also, it makes it possible to use whatever variables vendor’s declare to use in  `scss/base/` and maintain graphic consistency.

**Note:** I try to make the most of vendor’s customization possibilities before creating styles of my own. Especially **Foundation** has a lot of styles already structured, solidly organized and easy to customize. All you need to do is uncomment and edit variables in `scss/vendor/foundation/_settings.scss`. That way you’ll make the most of the framework and keep your stylesheet clean and tidy.

## 1.2) scripts/

Where all the Javascript lives. Out of the box, **Wp-Base** comes with some 3rd party scripts I like. Most of them are not enqueued in Wordpress by default, even though the structure to do so is in place (this will become clear after covering `includes/`).

### 1.2.1) scripts/vendor/
 
Although that is not covered in this section, know that **Wp-Base** endeavours to get the 3rd party Javascript it needs from CDN’s and only if that fails it resorts to these files. Therefore they’re here more as a fallback than anything else. Also, some more obscure scripts might not be available in CDN’s and so this is where they’ll be fetched from.

`scripts/vendor/` packs:

**jQuery 1.11.3**  
<http://jquery.com/>  
Wordpress comes packing jQuery by default, but as per usual practice the built-in version gets deregistered and registered back.

**jQuery mousewheel 3.1.13**  
<http://github.com/jquery/jquery-mousewheel/>  
Adds mouse wheel support. Some scripts require it for full functionality.

**simpleGridWordPress’ Javascript**  
<http://github.com/ericbdev/simpleGridWordpress/>  
**Wp-Base** takes much inspiration from Eric Bright’s simpleGridWordPress. These are some of simpleGridWordPress’ Javascript functions. For implementation reasons it required a few adaptations, but the code is Eric’s.

**FancyBox 2.1.5**  
<http://fancyapps.com/fancybox/>  
An quite popular alternative version of LightBox.

**Foundation 5 Responsive Library**  
<http://foundation.zurb.com/>  
This is part of **Foundation**; it is required by some of the components.

**Slick Slider 1.5.5**  
<http://kenwheeler.github.io/slick/>  
Quite simple and easy to use.

> **Note:** Some of these scripts came with images or stylesheets. Images will be in `images/vendor/` (following the same organizational criteria as the other folders); .css styles I converted to .scss and placed homonymously in `scss/vendor/`. For how the scripts in themselves work you’ll have to consult the vendor’s documentation (links are provided).

### 1.2.2) scripts/base/

Entirely customizable. For a matter of organization at least two files are provided: `scripts/base/functions.js` and `scripts/base/inits.js`. The first stores function definitions, the second stores inits that trigger procedures.
 
I have added a few functions of mine as I use them recurrently in my projects. In it’s time I will post documentation on what they’re for and how to use them.

### 1.2.3) scripts/base.js

`scripts/base.js` calls the init functions defined in `scripts/base/inits.js` in the proper moment. Again, this could all be done in one code sheet, but I find that messy and harder to maintain.


## 1.3) includes/

This is where the PHP files responsible for making the theme work go. Ultimately, **Wp-Base** could live without `scss/`, `css/` or `scripts/`; it wouldn’t make much of a website, but it would still work: back-end and front-end would still communicate, information would still be passed, etc.. Without `includes/`, that would not happen and you would just end up with a blank page staring at you.

One of the aspects about this folder is that the line that keeps its `vendor/` and `base/` subfolders apart is a lot thinner than in the other folders. Up until here `base/` would mostly do what it would without it necessarily having to do with what goes on in `vendor/`. In some cases it might even fetch information from 3rd party code, but that wasn’t required. Here things change: `base/`’s files configure what 3rd party code does.

### 1.3.1) includes/vendor/

`includes/vendor/` packs:

**CMB2**  
<http://github.com/WebDevStudios/CMB2/>  
*“CMB2 is a developer's toolkit for building metaboxes, custom fields, and forms for WordPress [...].”*

**WP Custom Post Type Class v1.3.3**  
<http://github.com/jjgrainger/wp-custom-post-type-class/>  
*“A single class to help you build more advanced custom post types quickly.”*

**Top Bar Walker**  
<http://gist.github.com/mirzap/4046020/>  
*“WordPress Walker for ZURB's **Foundation** Top Bar. Customize the output of menus for **Foundation** top bar classes and add descriptions.”*

### 1.3.2) includes/base/

Here we get to the real juice of **Wp-Base**’s configuration. Some files here are rather self explanatory, others have a little more to it. Also, some feature code that I created, others are a blend of code from 3rd parties with my own. That being said, some do not require much of a detailed breakdown while others are worthwhile the trouble. For those, case-specific documentation was made available and so here will follow a mere description of what each one does, not how it does it.

`includes/base/custom-meta-boxes.php`
Configures custom meta boxes in the fashion intended by the vendor. **Wp-Base** functionality was added for removing unintended fields from particular pages or templates.

`includes/base/custom-post-types.php`
Configures custom post types and custom taxonomies for them. Although the function where custom post types is **Wp-Base**-native, it follows vendor’s specifications (which are much the same as Wordpress’).

`includes/base/google-fonts.php`
**Wp-Base** functionality for registering and enqueueing Google Fonts.

`includes/base/helpers.php
Auxiliary code for basic functionality.

`includes/base/scripts.php`
**Wp-Base** functionality for registering and enqueueing Javascript code.

`includes/base/shortcodes.php`
Shortcode functions.

`includes/base/wpml-support.php`
Where I work, **WPML** is widely used for multilingual support. This was written to complement **WPML**’s functionality when it’s active, while creating fallbacks for when it’s not.

### 1.3.3) includes/base.php
Required in `functions.php`, `includes/base.php` is the very spine of **Wp-Base**. Of course, in the end, it is functions.php (in the root folder of any Wordpress theme) that actually talks to Wordpress, yet all of the fundamental Wordpress setup was deferred to this file. This targets both centralizing all of that setup and clearing functions.php so that all the hard-code that goes into it is theme-specific, setting basic Wordpress-related operations as much away as possible from it.

All of the code in `includes/base.php` is associated with a particular Wordpress hook. This association is either imposed by how Wordpress works or advised by the Wordpress Codex. If neither of these cases is verified, common-sense/practice gets the decisory role on where things go.

The order in which hooks are written is in conformity with Wordpress’ Plugin API/Action Reference, although this is just a form aspect since Wordpress ends up figuring out order of execution on his own.

## 1.4) Scheme

Below is a rough schematic of how **Wp-Base** is laid out. In all, it is a rather common Wordpress theme structure.

![scheme](http://picpaste.com/pics/8CePEzjL.1457733042.png)