There is a Node.js runtime embedded in Jaspiler. It hosts multiple Babel flavored transform plugins that transform the Java code at AST level. Thanks to [Javet](https://github.com/caoccao/Javet) (an awesome way of embedding Node.js and V8 in Java), Jaspiler is able to run JavaScript code easily.

![jaspiler design overview](https://github.com/caoccao/Jaspiler/assets/17514279/dc7aa312-5cd6-42aa-8bee-08e077699c2f)

With the help of [Javet](https://github.com/caoccao/Javet), Jaspiler injects a global namespace `jaspiler` that enables the transform, AST manipulation, etc.
