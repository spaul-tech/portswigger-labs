## Lab  16 : Reflected XSS with some SVG markup allowed


Captured the request , it has same vulnerability as lab 14,15.

I sent the request to Intruder.

Set the attack as :

```
GET /?search=<§§> HTTP/2
```

Then copy the tags for attack from [XSS Cheat Sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet) . And paste in payload configuration.

Got some 200 responses.



From here I choose `svg` . Tested by putting `<svg></svg>` in search parameter.



It actually runs.
As `svg` is just a container; it doesn't have its own animation timeline. So from above screenshot we also got `animatetransform` and `image` as a tag which will work. So we'll use any one of this with the `svg`.

So first I tested with `image` .
Copied the events from xss cheat sheet and pasted in payload configuration.

- I set the search parameter as :

```http
GET /?search=<svg><image%20§§=1> HTTP/1.1
```

From here I got 200 response for `onbegin` , but `image` doesn't work for attribute `onbegin`, `onbegin` works for animation purpose , which means we can't exploit using `image`.

- Now tested with `animatetransform` and set the payload as:

```http
GET /?search=<svg><animatetransform%20§§=1> HTTP/1.1
```
For this got same 200 response , and `animatetransform` will work with `onbegin`.

I tested this in the lab and it worked .



We need to close it with `>` so our next payload runs.
```http
?search='><svg><animatetransform+onbegin%3D1>
```



Now it's closing properly , now it's time to give xss payload so that we get alert.

Final payload is :

```http
?search='><svg><animatetransform+onbegin%3Dalert(1)>
```
