# Goals

In this tutorial, you are going to learn:

* How to create a Jaspiler runtime environment.
* How to write your first Jaspiler script.
* What is the typical Jaspiler script development workflow.

# Steps

* Download the all-in-one jar file Jaspiler-${version}.jar from the latest [Actions](https://github.com/caoccao/Jaspiler/actions).
* Create a JavaScript file `01_quick_start.js` as follows:

```js
const result = jaspiler.transformSync(
  `package com.test;
  public class A {
  }
  `,
  {
    plugins: [{
      visitor: {
        Class(node) {
          node.simpleName = jaspiler.createName('B');
        },
      },
    }],
    sourceType: 'string',
  });
console.info(result.code);
```

* Execute the command as follows:

```sh
java -jar Jaspiler-${version}.jar 01_quick_start.js
```

* The output is as follows:

```java
package com.test;

public class B {
}
```

The complete code is at [01_quick_start.js](../blob/main/scripts/node/tutorials/01_quick_start.js)

# Summary

A typical Jaspiler script development workflow consists of the following steps.

* Create `test.js`
   * Write a plugin (optional)
   * Write a visitor (optional)
   * Write some event listeners (optional)
   * Write transformation logic in the listeners (optional)
   * Call `jaspiler.transformSync` in the end
* Call `java -jar Jaspiler-${version}.jar test.js`