## Lab 17 : Reflected XSS in canonical link tag

First I inspected the site saw the `canonical` is stored in the `<link>` tag.


Then I searched a string by adding `?` :
```http
https://0a9b006a04007cf7809e03aa00a90018.web-security-academy.net/?hello
```

It also stored in the `href` :
```http
<link rel="canonical" href="https://0a9b006a04007cf7809e03aa00a90018.web-security-academy.net/?hello">
```

Saw the solution of the lab , it used a special attribute `accesskey`, the payload is :
```http
https://YOUR-LAB-ID.web-security-academy.net/?%27accesskey=%27x%27onclick=%27alert(1)
```

Decoded payload is : `'accesskey='x'onclick='alert(1)`

- The site wraps the input in single quotes inside the `href` value, so `%27` (`'`) closes that attribute early.
- `accesskey='x'` then gets parsed as a brand-new attribute on the `<link>` element.
- `onclick='alert(1)'` adds a click handler.
- Angle brackets (`< >`) are HTML-encoded by the site, so we can't close the tag or inject a new element.

In chrome press:

- On Windows: ALT+SHIFT+X
- On MacOS: CTRL+ALT+X
- On Linux: Alt+X
To see the alert trigger.