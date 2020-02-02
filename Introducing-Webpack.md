### What is a Webpack?
* Webpack is actually a bundler but it actually is more than that.
* A bundler alone would just concatenates files.
* Wepack does it but also optimize your files and you hook in various plugins and so called loaders to transform the files.

### How Webpack works?
* Behind the scenes, webpack has 4 important features.
* It always needs at-least one **entry point**. You can have multiple ones. This could be out app.js file, our root javascript file which mounts our react application to the dom.
* It needs this file since it then analyzes the dependencies of this file and the root entry file will have a dependency to another file which then in turn has more dependencies, so Webpack can build up a dependency graph starting with the root entry file. So, it can understand which files make up our application, if we give it our entry file. It then analyzes all the dependencies and bundles them together into an **output**. We specify it like a bundle.js. We specify the file name and where it should go.
* In between, there two other features we can utilize.
* Loaders: Loaders are applied on a per file level. We can say, all JS files should get handled by "loaderX". All CSS files should get handled by "loaderY".
* babel-loader and css-loader are two popular examples.
* Loaders are file dependent or apply file dependent transformations.
* We also have plugins where loaders are applied on a per file basis, plugins instead take the concatenated files, so bundle but before it's written to the output.
* Such as uglify. This is on a global level and happens after the loaders did their job.

Entry => Loaders => Plugins => Output


### Basic Workflow Requirements
1. Compile ES6 to ES5
2. Handle JSX
3. CSS Autoprefixing
4. Support Image Imports
5. Optimize the code
