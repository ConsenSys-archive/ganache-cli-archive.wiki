The TestRPC depends on resources that aren't installed on Windows by default. Before installing via `npm`, perform the following:

1. Install [Visual Studio Community Edition](https://beta.visualstudio.com/downloads/). If you choose a custom installation, the bare minimum items that need to be checked are all pertaining to Visual C++. 
1. Install [Python 2.7](https://www.python.org/download/releases/2.7/) if not already installed, and make sure to [add its install location to your PATH](http://www.anthonydebarros.com/2014/02/16/setting-up-python-in-windows-8-1/).
1. Install OpenSSL from [here](http://slproweb.com/products/Win32OpenSSL.html). Make sure to choose the right package for your architecture, and only install the full package (not the light version). You **must** install OpenSSL at its recommended location - do not change the install path.
1. Create a "tmp" directory at the root of your default drive.
1. Add the directory containing "solc.exe" to your path. The binary is available in [the latest webthree-umbrella release](https://github.com/ethereum/webthree-umbrella/releases).

Afterward, if you're installing the TestRPC globally, run the following in a command prompt:

```
$ npm install -g ethereumjs-testrpc
```

Or, if you've downloaded the source, `cd` into the directory and run:

```
$ npm install .
```

If you're still having some issues, you might want to install [gitBASH for Windows](https://git-for-windows.github.io/)

Cheers! Please file an issue if there are errors in this wiki. Thanks!