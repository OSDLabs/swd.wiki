It can be overwhelming when starting out on this project because of the sheer number of elements in the modern Javascript ecosystem. In order to get you started as soon as possible, this page has summaries and links to all the concepts used in this project.

 This allows you to quickly start off with bug fixes and improve code understanding while eliminating the time and effort required to find learning resources.

## Complete working of the starter kit used

Check [here](https://github.com/kriasoft/react-starter-kit/wiki/Extremely-detailed-guide-to-how-react-starter-kit-is-wired-and-works,-from-beginning-to-end).

## Babel and Webpack

For a brief intro to these concepts, go [here](http://stackoverflow.com/questions/38210938/what-is-the-purpose-of-export-in-react-component-declaration#answer-38211293).

## CSS Modules

This project uses CSS modules for component styling.  
For a primer on CSS modules and why it is needed, check [here](https://glenmaddern.com/articles/css-modules).

An isomorphic style [loader](https://github.com/kriasoft/isomorphic-style-loader) is used for loading the styles into the React DOM when they are imported into a React component. In other words, it adds the corresponding CSS for a component by adding the 'style' tag in the React DOM for that component.  
For more clarity, check [this](http://stackoverflow.com/questions/34039826/webpack-style-loader-vs-css-loader).  

To bring it all together and check how the above concepts work with each other, see [this](http://javascriptplayground.com/blog/2016/07/css-modules-webpack-react/).
