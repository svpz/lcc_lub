# LCC and LUB
LCC is a C compiler that *tries* to implement a C compiler.
It translates ANSI C to X86-64 Windows ASM. (only one backend is coded)

Currently I have not tried to link the binaries generated with any other libraries, so I am not sure it is going to work or not.

## LUB
Since this compiler is created solely for my internal usecase, I have created a small package manager for myself.

LUB helps you manage your packages and also do some configuration.

```
lub init
```
This command will create a bare minimum folder structure for you.

![project structure](./imgs/proj_str.png)

The main.c is a file created for you to start coding. (its my pref of using main.c as entrypoint)

The interesting folder is the pkgs folder. It is a special folder which will contain all the external packages and libraries for our project.

If you open `lub.toml`, you will see:
```toml
[packages]
lcc-stdlib = "https://github.com/svpz/lcc-stdlib"

[commands]
build = "lcc main.c"
exe = "main.exe"
```

In packages section, you can define all of your packages.
The name doesnot matter, but the link does.
The link must be a link to git repository.
Add as many package as you want.

Now to install, just use:
```
lub install
```

It will install all of the uninstalled package from the toml file. 

NOTE: there is no support of version of packages. always the latest version of the packages will be downloaded.

The commands section are regular cli commands:
```sh
# to invoke build
lub run build
```

Also, there are more configuration we can do here:
```toml
[runtime]
path = "runtime" 
```
We can also add in a path of runtime folder, which must only contain VALID NASM x86-64 ASSEMBLY and all of them will be included when the code generator generates the combined assembly before converting it to object.

Also, I have added:
```toml
[compiler]
backend = "x86_64_windows"

[compiler.tools]
assembler = "nasm"
assembler_flags = ["-f", "win64"]
linker = "gcc"
linker_flags = []
```
These will be for future purpose if i ever want to extend this to other backend or platform.

## LCC
Now let's also see the language. Almost all the major stuffs of ANSI C is supported. So use the same syntax for code.

I have implemented my own preprocessor, since I wanted my code experince be faster and easier for me.

So, here are some of my opiniated things:
```c
#define NULL 0 // works fine

#ifndef STDIOFN_H
#define STDIOFN_H
#endif

// ehich ever file you are in, you can use pkgs/... and it will use the
// pkgs folder, so pkgs is a reserved folder name
#include "pkgs/lcc-stdlib/io/iofn.c"

// The preprocessor automatically defines your OS as a macro:
WINDOWS  // If on Windows
LINUX    // If on Linux
MACOS    // If on Mac
```

#### Some defined functions
I am still implementing the core standard library for lcc, but till date I have coded following:

> umm!! check here: https://github.com/svpz/lcc-stdlib


