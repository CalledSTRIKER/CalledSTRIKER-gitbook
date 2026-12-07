# Prototype Pollution

As security technologies evolve, the Prototype Pollution vulnerability emerges as one of the new challenges facing developers and security experts. This vulnerability, which allows attackers to manipulate JavaScript objects, requires constant awareness and the application of sound coding practices to effectively mitigate it.

#### But first, let's understand: What is an object in JavaScript?

An object is essentially a collection of "keys" and "values" pairs, separated by a comma.



<figure><img src="../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

Values can contain almost any type of data, such as numbers, text, functions, and even other objects. It's worth noting that keys in objects are often referred to as "properties," representing the data or functions associated with the object.

You can access object properties using two methods:

* Dot notation
* bracket notation.

Both can be used to access the same properties, although there are some differences, which we won't dive into now.

As mentioned earlier, objects can contain functions as well:

<figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

#### What is a prototype in JavaScript?

In JavaScript, every object is linked to another type of object known as a prototype.

By default, JavaScript automatically assigns built-in prototypes to new objects.

To clarify this further, here are some examples of prototypes:

* `Array.prototype`: The prototype that contains built-in functions and properties for arrays.
* `Function.prototype`: Contains the basic functions for all functions.
* `Object.prototype`: The top-level prototype in the chain, containing the general properties for all objects.

These prototypes provide a set of ready-to-use functions and properties for objects.

#### How does object inheritance work in JavaScript?

When we try to access a property of an object, the search doesn't stop at the object itself. The property is also searched for in the object's prototype.

<figure><img src="../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

**Prototype chain:**

The prototype chain refers to the hierarchical sequence of prototypes in JavaScript.

It's important to understand that the prototype itself is an object, meaning it also has its own prototype. This sequence continues until we reach the base prototype, which is `Object.prototype`, whose prototype is null.

In other words, `Object.prototype` is the end of the prototype chain, with no higher prototype. All objects in JavaScript are ultimately linked to this prototype, providing a common foundation for properties and functions. Although this concept may seem confusing at first, it becomes clearer when you realize that everything in JavaScript is essentially an object.

**Accessing an object's prototype:**

Every object in JavaScript has a `__proto__` property, which allows you to access its prototype.

<figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

#### Prototype Pollution:

This vulnerability occurs when an object's prototype is altered, leading to unwanted effects on all objects linked to that prototype. For example, if an `isAdmin` property is added to an object's prototype with a value of true, all JavaScript objects will inherit this property. This presents the vulnerability, as an attacker could exploit this modification to elevate their privileges to admin rights in an unauthorized manner.

It's worth noting that if this property is pre-defined in the object, you cannot modify it, as shown in the image.

<figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

We can also use `constructor.prototype` if `__proto__` has been blocked by developers, achieving the same result:

<figure><img src="../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

#### Why does it happen? Insecure object merge.

Everything so far shows what a polluted prototype does, without showing how attacker input gets there. In almost every real case the answer is a merge function that does not check its keys.

A merge copies properties from a source object into a target. When a value is itself an object, the function calls itself to go deeper:

```javascript
function merge(target, source) {
  for (const key in source) {
    if (typeof source[key] === 'object' && typeof target[key] === 'object') {
      merge(target[key], source[key]);
    } else {
      target[key] = source[key];
    }
  }
  return target;
}
```

Nothing here validates `key`. When the source carries a key named `__proto__`, `target["__proto__"]` resolves to the object's prototype, so the recursive call writes directly into it.

Sending this:

```json
{"__proto__": {"isAdmin": true}}
```

leaves `isAdmin` sitting on `Object.prototype`, and every object in the process inherits it.

One detail makes this easier to exploit than it looks. Writing `{"__proto__": ...}` as a literal in your own code sets the prototype and creates no property at all. `JSON.parse()` treats the same text as an ordinary string key:

```javascript
const payload = JSON.parse('{"__proto__": {"isAdmin": true}}');
Object.keys(payload); // ["__proto__"]
```

So a JSON body from the user keeps the key intact all the way to the merge.

The same pattern turns up in:

* Merging a user supplied options object into a default config
* Query string parsers that build nested objects, where `?__proto__[isAdmin]=true` becomes the payload
* Deep clone helpers, which are merges into an empty object
* Set by path helpers with an attacker controlled path, such as `lodash.set(obj, "__proto__.isAdmin", true)`

Real libraries have shipped this bug, including `lodash` in `merge`, `defaultsDeep` and `set`, and `jQuery` in `$.extend(true, ...)`.

The fix at this level is to skip the dangerous keys before writing:

```javascript
for (const key in source) {
  if (key === '__proto__' || key === 'constructor' || key === 'prototype') continue;
  // ...
}
```

Creating the target with `Object.create(null)` also helps, since an object with no prototype has no `__proto__` to reach.

***

Now there are two types:

**Server-side Prototype Pollution:** Occurs when the vulnerability is exploited on the server, affecting JavaScript objects in the server environment, leading to more significant security risks.

Under it is the **Reflected Prototype Pollution:** In the first image, the API's normal response is shown. In the second image, after adding the testing property, we observe the reflection of this property in the response, indicating prototype pollution:

<figure><img src="../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

**Non-Reflected Prototype Pollution:**

There are various techniques, and we'll mention just one—json spaces override, a feature in the Express framework that allows you to set the number of spaces in the response. We need to select the Raw tab in BurpSuite to notice the change.

In the first image, the API's normal response is shown, while in the second, we can see the difference in the response structure, where the number of spaces has increased, signaling the presence of the vulnerability.

<figure><img src="../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

We can also simply change the value of `isAdmin` to true using the same method, as shown in the last image.

<figure><img src="../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

**The Potential for Escalation to RCE (Remote Code Execution):**

When the vulnerability exists on the server-side, there is potential for escalation to RCE. There are pre-tested techniques that eliminate the need to search for exploitable properties, most notably involving the `child_process` library, which contains functions like `spawn()`, `fork()`, and `execSync()`.

For example, let's see how the `fork()` function works:

<figure><img src="../.gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

We can see clearly that it accepts an options object as an argument, which includes the `execArgv` property—a string array passed as arguments to the Node.js program (the program that runs JavaScript files) when executing child.js. Leaving this property undefined opens the door for vulnerability escalation.

To clarify further, we'll examine the `fork()` function's code on GitHub:

<figure><img src="../.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>

We can observe the line of code that can be leveraged to escalate the vulnerability:

```javascript
execArgv = options.execArgv || process.execArgv;
```

This means `execArgv` is assigned to `options.execArgv` if it exists, or to `process.execArgv` if `options.execArgv` is undefined. This behaviour allows for exploitation, as we can manipulate the values in `execArgv`.

The values we will use in `execArgv` are:

```
--eval=require('child_process').execSync('curl <attacker url>')
```

Hopefully, this is clear. Now let's apply this in practice:

<figure><img src="../.gitbook/assets/image (19).png" alt=""><figcaption></figcaption></figure>

Here is the request we received:

<figure><img src="../.gitbook/assets/image (20).png" alt=""><figcaption></figcaption></figure>

Of course, you can execute any system commands you want, but for this example, we just used curl.

**Client-side Prototype Pollution:**

So far we were talking about server side prototype pollution.

Client-side Prototype Pollution Occurs when the vulnerability is exploited in the browser environment, affecting JavaScript objects in the user interface.

Client-side prototype pollution is considered less dangerous than the server-side type, as it can lead to XSS (Cross-Site Scripting) vulnerabilities, which, while serious, are not as critical as RCE.

For example, we have this website:

<figure><img src="../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

If we inject the query inside the URL and visit the browser's DevTools, we can create an object (a) and find that the vulnerability has indeed affected all objects.

<figure><img src="../.gitbook/assets/image (24).png" alt=""><figcaption></figcaption></figure>

Now, we need to search for a "gadget," which is a property that can be exploited. An example of a gadget is the `execArgv` property mentioned earlier in the server-side vulnerability.

When searching through the JavaScript files available on the site, we can observe that the `transport_url` property can be used, as it will be placed inside the src attribute of a `<script>`, as shown in the image:



<figure><img src="../.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (23).png" alt=""><figcaption></figcaption></figure>

Thus, we can inject an XSS exploit inside it, combining it with prototype pollution. Finally, here's the exploit:

<figure><img src="../.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (27).png" alt=""><figcaption></figcaption></figure>

There is a tool from Portswigger called DOM Invader that automates this process, and I recommend checking it out.

#### Conclusion

Prototype pollution poses a significant challenge for developers and security experts in the JavaScript world. As applications increasingly rely on JavaScript, the need for effective protection against these vulnerabilities becomes essential. Developers must adopt secure coding practices and implement strategies for early detection and patching of vulnerabilities.

To prevent prototype object alterations and reduce the risk of prototype pollution vulnerabilities, using the `Object.freeze()` method is an effective strategy.

<figure><img src="../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>

Using `Object.freeze()` ensures that the properties of a prototype object cannot be modified or new properties added, helping to enhance application security.

By gaining a solid understanding of how prototypes work and staying aware of potential risks, developers can minimize the impact of prototype pollution and ensure the security of their applications.

#### Sources:

* [https://portswigger.net/web-security/all-labs#prototype-pollution](https://portswigger.net/web-security/all-labs#prototype-pollution)
* [https://portswigger.net/web-security/prototype-pollution](https://portswigger.net/web-security/prototype-pollution)
