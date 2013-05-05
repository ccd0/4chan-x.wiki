Looking to port your userstyle from a v2-based fork to the current 4chan X? [See here](#selectors) to see how selectors have changed.

[General](#general)    
[Document Classes](#document)    
[Header](#header)    
[Quick Reply](#quick-reply)   
[Settings](#settings)   
[Menu](#menu)    
[Posts](#posts)      
[Selector Reference](#selectors)

### <a name="general"/> General
First thing's first: You're going to need a general knowledge of CSS in order to style 4chan X.

To view the basics of CSS, I recommend starting with [the CSS syntax article on w3schools.com](http://www.w3schools.com/css/css_syntax.asp) and working your way through. When you feel pretty comfortable, you can use the [Mozilla CSS reference](https://developer.mozilla.org/en-US/docs/CSS/CSS_Reference) page for *anything* you need to know about CSS.

Once you have the basics down, you can test out your CSS with the Stylish extension (for [Firefox](https://addons.mozilla.org/en-US/firefox/addon/stylish/?src=external-userstyleshome) and [Chrome](https://chrome.google.com/webstore/detail/stylish/fjnbnpbmkenffdnngjfgmeleoegfcffe)). [See the Stylish wiki](https://github.com/JasonBarnabe/stylish/wiki) for tips on writing your first userstyle.

### <a name="document"/> Document Classes
4chan X, like many other modern websites, adds many different classes to the document based on the options.

You can adds these classes to the beginning of your CSS selectors with `:root.class`

If you open your browser's element inspector (usually Inspect Element on right click of any page), you can see 4chan X's classes on the document, which is the \<html\> element.

<img src=http://i.imgur.com/ClZrVAz.png>

Here's an explanation of some of the general classes 4chan X adds:
- All v3 based 4chan X forks add a `fourchan-x` class to the document. You can use this if you want to support more than just 4chan X, like if 4chan Plus had a `#qr` that needed different styling from 4chan X's.
- `gecko`, `webkit`, and `presto` are added to the document depending on if the user is using Firefox, Google Chrome, or Opera, respectively.
- Theme classes are added depending on the user's choice of theme from the style selector. These are: `yotsuba`, `yotsuba-b`, `futaba`, `burichan`, `tomorrow`, and `photon`.
- This is specific to this fork of 4chan X, but `index`, `thread`, and `catalog` are also added to the document to make things easier for you to style based on the type of page you're on.
  - `index` refers to the board index. For example, http://boards.4chan.org/g/
  - `thread` is added if you're inside a thread. For example, http://boards.4chan.org/g/res/33549921
  - `catalog` is added if you're on a board's catalog. For example, http://boards.4chan.org/g/catalog

Example:   
`:root.gecko.index #qr { background-color: black; }`
- This would make the background color of the Quick Reply black if you're on a board index and using Firefox.