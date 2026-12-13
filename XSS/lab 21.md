## Lab 21 : Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped


Searched a string , then found the search result getting stored in JS code.

<img width="900" height="700" alt="Screenshot_2026-12-13_20_02_14" src="https://github.com/user-attachments/assets/b6ee4016-fb1f-40b3-a957-1d7005d88c65" />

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

<img width="1601" height="843" alt="Screenshot_2026-12-13_20_31_59" src="https://github.com/user-attachments/assets/64e14bce-3b92-4935-9b44-940026913705" />

Now we can trigger the alert , by typing `${alert(1)}`.
After hitting enter , the alert will show and in the site , this will show `0 search results for 'undefined'` .
