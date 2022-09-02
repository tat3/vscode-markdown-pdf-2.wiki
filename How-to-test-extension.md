## How to test developing extension

Run

```bash
$ yarn install
$ vsce package
```

Then you will get `markdown-pdf-2-x.x.x.vsix`.
To use .vsix,

* right-click on .vsix and select `Install Extension VSIX`
* open `EXTENSION` window, select `Install from VSIX...`, and open .vsix with file explorer.

## How to test developed extension

In case of Linux, you needs virtual desktop environment, for example `xvfb-run` in Ubuntu.
Otherwise you will get a `Missing X server or $DISPLAY` error.

To run test, run
```bash
$ sudo apt install xvfb
```

Then run

```bash
$ xvfb-run yarn test
```
