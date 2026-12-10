## Lab 19 : Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped

Searched a string `hello` , it got inserted in a JS variable `searchTerms` and from that it's getting write to a `img` tag.

<img width="850" height="700" alt="first-test" src="https://github.com/user-attachments/assets/43a586fe-12e4-4b15-a571-f6870eb690ad" />


Now added a `'` in the string `'hello` .

```html
                    <script>
                        var searchTerms = '\'hello';
                        document.write('<img src="/resources/images/tracker.gif?searchTerms='+encodeURIComponent(searchTerms)+'">');
                    </script>
                    <img src="/resources/images/tracker.gif?searchTerms='hello">
```

Before the `'` , a `\` got added in the JS variable.

Let's test with adding a backslash in , `\'hello` .


<img width="850" height="700" alt="second-test" src="https://github.com/user-attachments/assets/d6e22404-3bd6-4eab-9e50-08e249e8e732" />

For this I can't see the `img` tag, so it's verified that by adding this type of string, vulnerability exists.  

We can see now at the `searchTerms` variable we made a blank string at the start with `'\\'` , and after this the `hello` string is there and it's not getting inside the variable.

So to include that in the variable we can use any arithmetic operator.

So our main payload will be :

```text
\'-alert(1)//
```

<img width="850" height="700" alt="final-payload" src="https://github.com/user-attachments/assets/498f57ac-a591-448e-98d0-6834108e8a9b" />


The `searchTerms` variable will treat `alert(1)` as an operand and run it inside the `img` tag. Then `//` will block the rest of the JS code, and by this without proper sanitizing it's getting out of the code and getting added in `img` tag with a value `NaN`.
