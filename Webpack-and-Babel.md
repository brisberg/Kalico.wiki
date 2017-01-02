To configure Webpack to produce a singular `bundle.js` file, and use Babel to transpile ES6 you must include the following configuration files in your project:

```
webpack.config.js
.babelrc
```

Also, for React specific syntax, add the following packages to your `package.json` file:

```
 "babel-core": "^6.21.0",
 "babel-eslint": "^7.1.1",
 "babel-loader": "^6.2.10",
 "babel-preset-react": "^6.16.0",
 "webpack": "^1.14.0"
```