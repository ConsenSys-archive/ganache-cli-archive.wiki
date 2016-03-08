The TestRPC depends resources that aren't installed by default on Windows. In order to install the TestRPC, you must follow these steps first before running `npm install`:

1. Install [Python 2.7](https://www.python.org/download/releases/2.7/) if not already installed, and make sure to [add its install location to your PATH](http://www.anthonydebarros.com/2014/02/16/setting-up-python-in-windows-8-1/).
1. Install OpenSSL from [here](http://slproweb.com/products/Win32OpenSSL.html). Make sure to choose the right package for your architecture, and install the full package (not the light version). You *must* install OpenSSL at its recommended location - do not change the install path.

Afterward, if you're installing the TestRPC globally, run the following in a command prompt:

```
$ npm install -g ethereumjs-testrpc
```

Or, if you've downloaded the source, `cd` into the directory and run:

```
$ npm install .
```

Cheers! Please file an issue if there are errors in this wiki. Thanks!