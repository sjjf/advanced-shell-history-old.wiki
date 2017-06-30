1.  summary How to compile and install from source
2.  labels Phase-Implementation,Phase-Deploy,Phase-Support

Introduction
============

To compile and install this program from source you will need a basic linux toolchain (g++, gcc, libc and make) and the ability to sudo on the target system. This guide will walk you through compiling and installing everything from source.

If you are running Mac OSX, you may need to perform an extra step.

Steps
=====

1. If you are running OSX - please refer to the [OSX
Notes](HOWTO_Install_In_OSX.md)

2. Open a new terminal window.  The following steps will be performed within the shell.

3. Download and unpack the source tarball (or minimal source tarball). Alternatively, you can [checkout the repository](https://github.com/sjjf/advanced-shell-history/) and continue building from the next step.

```bash
$ curl -s https://github.com/sjjf/advanced-shell-history/archive/master.zip -o /tmp/ash-src.zip
$ cd /tmp
$ unzip ash-src.zip
```

4. Compile the code.

```bash
$ cd /tmp/advanced-shell-history-master
$ make build
```

NOTE: If there are problems compiling the C++ source on your system, you can build a Python-only version instead.

```bash
$ make build_python
```

5. If you wish to install the package system-wide, you can use the included makefile target to do so.  If you do NOT want to install the package system-wide, see the guide for [custom installations](HOWTO_Custom.md).

```bash
$ sudo make install
```

You can also install the Python-only version if there are problems with the C++ version.

```bash
$ sudo make install_python
```

6. Cleanup (Optional).

```bash
$ cd /tmp
$ rm -rf advanced-shell-history-master ash-src.zip
```

7. Congratulations!  The code compiled and is installed, but you are not quite done yet.  You still need to enable automatic logging for your account.

[Next](HOWTO_Begin.md)
=====================

To learn about how to begin using the program, look at [this guide.](HOWTO_Begin.md)
