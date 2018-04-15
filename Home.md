# Welcome to the Javascript-valueOf-and-toString- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-NaN-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-truthiness-undefined-/wiki)
***

Javascript objects like [_**JSON**_](https://www.w3schools.com/js/js_json_intro.asp) or [_**Math**_](https://www.w3schools.com/js/js_math.asp) can be converted to **strings** by calling the [_**toString**_](https://www.w3schools.com/jsref/jsref_tostring_number.asp) method and to **numbers** by calling the method [_**valueOf**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/valueOf).

Javascript allows to define these methods. As an example a following code section from the file "**objects.js**" shall be shown:

```javascript
var container = 
	{
		toString: function()
		{
			return str.value;
		},
		valueOf: function()
		{
			return num.value;
		}
	};
```

A general question could occur here: "Which method does javascript prefer when using the plus operator?"
It is _**valueOf**_ and the purpose of this project is to show that.

To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.