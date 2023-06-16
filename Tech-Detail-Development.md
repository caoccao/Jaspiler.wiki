# Environment

| OS      	| Linux/Windows/MacOS 	|
|---------	|---------------------	|
| JDK     	| 17                  	|
| IDE     	| Intellij IDEA       	|
| Gradle 	| 8.1+                 	|
| Node.js 	| 18+                  	|

* After Node.js is installed, please run the following commands. The npm libraries are required by some unit test cases.

```shell
cd scripts/node
npm install
```

# Build

```shell
gradle build
```

# Test

```shell
gradle test
```