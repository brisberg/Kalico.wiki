The minimum configuration required to enable `ESLint` for the project is to `npm install` the following dependencies:
* babel-eslint
* eslint
* eslint-plugin-react

As well as add a `.eslintrc` file to the project root directory. This file can be customized to any linter ruleset you need, though I simply used the Facebook JS ruleset.

You can run the linter with `./node_modules/.bin/eslint`

## SublimeLinter

Many modern editors include plugins for automatically running `ESLint` on your code. My editor of choice is Sublime Text 3 and this requires a bit more configuration. You will need to install the `SublimeLinter` package, as well as `SublimeLinter-contrib-eslint`.

Then register the linter in either your `Sublime User Settings`, or your `Sublime Project Settings`:
```
"SublimeLinter":
	{
		"linters":
		{
			"eslint":
			{
				"@disable": false,
				"args": [],
				"esversion": 6,
				"excludes": []
			}
		}
	},
```

*Note*: `ESLint` will not play nicely with `JSHint` if you already have that running on your project. I recommend using only `ESLint` for React projects.

Why ESLint?: https://www.sitepoint.com/comparison-javascript-linting-tools/