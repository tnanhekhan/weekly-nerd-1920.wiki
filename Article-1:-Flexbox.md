# Flexbox is amazing
As a developer who recently started to dabble with CSS, Flexbox is a godsend. Here are a few basic things you can do with Flexbox to make your life easier.

## Table of Contents
- [Centering Elements](#centering-elements)
- [Columns and Rows](#columns-and-rows)
- [Wrap Elements](#wrap-elements)
- [Pitfalls](#pitfalls)
- [Sources](#sources)

## Centering Elements
It is a bit of a meme how convoluted it is to position elements with CSS.

![center css meme](https://memegenerator.net/img/instances/81908073/and-that-developers-is-how-you-vertically-center-in-css.jpg)

So here is a bit of a guide for how to use flexbox for all your positioning needs.

Here is a square box in css:
![box](https://i.imgur.com/7NcpGd9.png)

If I wanted to center the text in the box only vertically, I just have to add `display: flex; align-items: center;`:

![vertical center box](https://i.imgur.com/J2JvHys.png)

If I wanted to center the text in the box only horizontally, I have to change`align-items: center;` to `justify-content: center;`:

![horizontal center box](https://i.imgur.com/mgB62hc.png)

If I wanted to center the text in the box both vertically and horizontally, I'll just have to use both `align-items: center;` and `justify-content: center;`

![both center box](https://i.imgur.com/71yTYvg.png)

Flexbox makes centering elements as easy as pie. Flexbox makes positioning elements as easy as pie. If I wanted to have the text in the bottom right corner, I can change `align-items: center; justify-content: center;` with `align-items: flex-end; justify-content: flex-end;`:

![bottom right box](https://i.imgur.com/ffVwrqp.png)

With only three lines of css you can position elements in any way you want.

## Columns and Rows
Flexbox positions elements in a row by default. That means that elements are aligned left to right on the vertical axis, as you can see in the image below: 

![row](https://i.imgur.com/NjLuGeo.png)

The parent container in which the box elements are contained only has `display: flex;`. This automatically aligns its child elements into a row that goes left to right. You can reverse the direction of the row so it goes right-to-left with `flex-direction: row-reverse;`:

![row-reverse](https://i.imgur.com/O0EKU2A.png)

As you can see the image above, the order of the boxes is reversed. The boxes are inserted from right to left and that means that the bottom most element is first.

With Flexbox you can vertically align these child elements in a column, all you have to do is add `flex-direction: column;` and the child elements are neatly formed in a column:

![column](https://i.imgur.com/o5iPAMM.png)

And just like `flex-direction: row-reverse;` you can reverse the direction of the column with `flex-direction: column-reverse;`:

![column-reverse](https://i.imgur.com/WEZNPRZ.png)

So if you wanted to, you could implement your own tables with flexbox.
 
## Wrap Elements
Here we have 9 boxes that due to only `display: flex;` are constrained to the same row:

![no-wrap](https://i.imgur.com/CxSedTX.png)

If we added more elements, the other elements would squish due to flexbox trying to fit all the elements on the same line. This is a problem because we also assigned each box to have a width of 100px and as you can clearly see the boxes aren't 100px wide. We can fix this problem with `flex-wrap`. All we have to do is add `flex-wrap: wrap` to the parent container and the elements are wrapped so there is a new line created whenever an element does not fit on the previous line:

![wrap](https://i.imgur.com/jy88hQE.png)


## Pitfalls
Flexbox is pretty amazing, but there are is a problem. According to [caniuse.com](https://caniuse.com/) there are a few browsers that do not support flexbox:

![caniuse](https://i.imgur.com/jj2bRmD.png)

It is mostly unsupported by older browsers like Internet Explorer 9 and Opera Mobile 12. These are used by around ~2% of all users. You could write a fallback with `display: table;` for example. Here is [some documentation by MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Backwards_Compatibility_of_Flexbox) for some help with the flexbox fallbacks.


## Sources
https://css-tricks.com/snippets/css/a-guide-to-flexbox/  
https://caniuse.com/#feat=flexbox  
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Backwards_Compatibility_of_Flexbox




