This page describes the necessary steps required for compiling Xeve project from scratch for Linux and Windows platforms.

# Linux

## Build configuration

### Main profile

```plaintext
$ cd /home/${USER}/git/xeve
$ mkdir build_main
$ cd build_main
```

```plaintext
$ cmake ..
```

### Base profile

```plaintext
$ cd /home/${USER}/git/xeve
$ mkdir build_base
$ cd build_base
```

```plaintext
$ cmake .. -DSET_PROF=BASE
```

## Compilation

```plaintext
$ make -j <threads>
```

## Installation

```plaintext
$ make install
```

## Uninstallation

```plaintext
$ make uninstall
```

## Creating DEB packages

```plaintext
$ make package
```

This will generate base and dev DEB packages.

# Windows

## Prerequisites

This guide require MSYS2 installed in your system. Detailed manual can be found on MSYS2 website: [https://www.msys2.org/](https://www.msys2.org/)

## MingGW 64 with MSVC compiler

Open “x64 Native Tools Command Prompt for VS 2019” then write in the opened command prompt the following command.

```plaintext
c:\msys64>msys2_shell.cmd -mingw64
```

This will cause the MinGW shell configured to use it with MSVC compiler to open.

All subsequent commands must be executed in the open MinGW shell.

### Build configuration

#### Main profile

```plaintext
$ cd /home/${USER}/git/xeve
$ mkdir build_main
$ cd build_main
```

```plaintext
$ cmake .. -G "MinGW Makefiles" -DCMAKE_C_COMPILER=cl -DCMAKE_CXX_COMPILER=cl -DMSVC=true -DCMAKE_WINDOWS_EXPORT_ALL_SYMBOLS=TRUE -DCMAKE_INSTALL_PREFIX=/usr
```

#### Base profile

```plaintext
$ cd /home/${USER}/git/xeve
$ mkdir build_base
$ cd build_base
```

```plaintext
$ cmake .. -G "MinGW Makefiles" -DSET_PROF=BASE -DCMAKE_C_COMPILER=cl -DCMAKE_CXX_COMPILER=cl -DMSVC=true -DCMAKE_WINDOWS_EXPORT_ALL_SYMBOLS=TRUE -DCMAKE_INSTALL_PREFIX=/usr
```

### Compilation

```plaintext
$ cmake --build . -j <threads>
```

### Installation

```plaintext
$ cmake --install .
```

### Uninstallation

```plaintext
$ cmake --uninstall .
```

### Creating NSIS installer

```plaintext
$ cmake --build . --package
```
This will generate NSIS installer for xeve.


## MingGW 64 with GCC compiler

Open MinGw64 shell, then write in the opened command prompt the following command.

### Build configuration

#### Main profile

```plaintext
$ cd /home/${USER}/git/xeve
$ mkdir build_main
$ cd build_main
```

```plaintext
$ cmake .. -G "MinGW Makefiles" -DCMAKE_INSTALL_PREFIX=/usr
```

#### Base profile

```plaintext
$ cd /home/${USER}/git/xeve
$ mkdir build_main
$ cd build_main
```

```plaintext
$ cmake .. -G "MinGW Makefiles" -DSET_PROF=BASE -DCMAKE_INSTALL_PREFIX=/usr
```

### Compilation

```plaintext
$ cmake --build . -j <threads>
```

### Installation

```plaintext
$ cmake --install .
```

### Uninstallation

```plaintext
$ cmake --uninstall .
```

### Creating NSIS installer

```plaintext
$ cmake --build . --package
```
