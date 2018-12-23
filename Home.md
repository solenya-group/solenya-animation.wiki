Here's a visual representation of the sliding algorithm with a spreadsheet:

![Solenya Animation Logic](https://s3.eu-west-2.amazonaws.com/solenya-media/solenya-animation-logic.png)

* `Green`: the starting element that's exiting
* `Red`: the ending element that's entering
* `Dark`: the portion of the element visible to the window
* `Light`: the portion of the element invisible outside of the window
* `A`: *above* `B`
* `direction`:  `1` if sliding `forwards`; `-1` if sliding `backwards`
* `outSize`: total height of the exiting element
* `inSize`: total height of the entering element
* `scrollPos`: the scroll position of the `A` in the window
* `calc scrollBy`: the calculation of how much to scroll by

The algorithm is horizontal/vertical agnostic.