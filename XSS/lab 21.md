## Lab 21 : Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped


Searched a string , then found the search result getting stored in JS code.



Now in google saw how to escape it, here we can't escape like I did in previous labs by backslash at front with a quotation.  

Template literals (backtick strings) have a feature regular `'...'` and `"..."` strings don't.  
`${...}` interpolation - anything inside `${ }` gets evaluated as real JavaScript while the string is still open.

Now sent this in search bar: `${searchMessage}` .  
Here I tested with `searchMessage` , as in the code it's already declared .  

Then in Console, I saw raw string which was triggered.
```
document.getElementById('searchMessage').innerText
"0 search results for '[object HTMLHeadingElement]'" 
```

And in Debugger , I can't see the html code, it still says `Loading...` , this definitely means there is a vulnerability exist.  



Now we can trigger the alert , by typing `${alert(1)}`.
After hitting enter , the alert will show and in the site , this will show `0 search results for 'undefined'` .