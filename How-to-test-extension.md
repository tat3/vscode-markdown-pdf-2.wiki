This page describes how to test extension.

We assume that there are two types of tests.

1. tests to check the behavior during development
   - e.g. in development environment
2. tests to ensure that a defined functionality has been implemented and is working properly
   - e.g. in CI

Here we explain how to test developing (1) / developed (2) extensions respectively.

## How to test developing extensions

package.json has a template of extension version.
You need replace it with some semantic version.

Run

```bash
$ yarn install
$ sed -i -e "s/EXTENSION_VERSION/0.1.0/g" package.json
$ vsce package
```

Then you will get `markdown-pdf-2-x.x.x.vsix`.
To use .vsix,

* right-click on .vsix and select `Install Extension VSIX`
* open `EXTENSION` window, select `Install from VSIX...`, and open .vsix with file explorer.

## How to test developed extensions

To test developed extension, you must run and pass test suites.

In Windows or MacOS, just run

```bash
$ yarn test
```

In case of Linux, you need virtual desktop environment, for example `xvfb-run` in Ubuntu.
Otherwise you will get a `Missing X server or $DISPLAY` error.

To run test, run

```bash
$ sudo apt install xvfb
```

Then run

```bash
$ xvfb-run yarn test
```

This method is the one shown on [code.visualstudio.com](https://code.visualstudio.com/api/working-with-extensions/continuous-integration).
