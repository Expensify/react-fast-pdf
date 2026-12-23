# `react-fast-pdf`

Awesome PDF viewer, that combines the best of others into one tool.

![Example](example/public/example.gif)

# Features

- Simple usage.
- Loads/previews PDF files of any size.
- Performance optimized.
- Easy customized.
- Support by Expensify.

# Local testing

The example uses the local package and shares its PDF.js dependency so the viewer and worker use the same version. Build the library before starting the example:

```sh
npm ci
npm run build
npm --prefix example ci
npm --prefix example start
```

Rebuild the library after editing its source.

# Deploying

This repo automatically publishes to NPM when PRs are merged to main.

# Contributing

Right now, contributions to this library are done under https://github.com/Expensify/App. Please refer to that repo and all it's guidelines for contributing.
