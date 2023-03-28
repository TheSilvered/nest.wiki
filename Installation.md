# Windows

To install Nest on Windows download the installer of the latest release and run
it.

You will also need to install Visual C++ Redistributable, an installer for that
can be downloaded at:

| Link                                             | Architecture       |
| ------------------------------------------------ | ------------------ |
| <https://aka.ms/vs/17/release/vc_redist.x64.exe> | 64-bit             |
| <https://aka.ms/vs/17/release/vc_redist.x86.exe> | 32-bit             |

# Linux

To install Nest on Linux you can install the precompiled binaries or
[compile it from source](#on-linux).

To Install it from the binaries download the `.tar.gz` file with the desired
architecture and extract it in the current directory with:

```bash
tar -xzf nest-[VERSION]-[ARCHITECTURE]-linux.tar.gz
```

Now run `./linux_install_[ARCHITECTURE].sh` to copy the binaries to
`/usr/libs/nest` and to `/usr/bin`