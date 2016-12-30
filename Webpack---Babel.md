To set up `Webpack` to produce a static asset bundle for our web frontend and use `Babel` to transpile ES6 React code into ES5, we need the following configuration files:

```
.babelrc
webpack.config.js
```

As well as the following packages in your `package.json` (versions may vary):

```
"babel-core": "^6.21.0",
"babel-eslint": "^7.1.1",
"babel-loader": "^6.2.10",
"babel-preset-react": "^6.16.0",
"webpack": "^1.14.0"
```

To build the `bundle.js` file, add the following command to your package.json:
```
"scripts": {
    "webpack": "./node_modules/.bin/webpack"
}
```

and build the bundle with `npm run webpack`