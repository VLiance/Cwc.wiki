## Welcome to the [Cwc](https://github.com/VLiance/Cwc/) wiki.

Learn how this use Cwc, a very simple compiler.
The modularity of it allow to plug any toochain and library easily. 

It use standard compiler flag and logic, no complicate hidden subprocess, we quickly obtain a result with few and clear instructions.

Also this provide the ability to generate any platform output binary since a multitude of backend toolchain can be selected.

Currently, these [toolchains](https://github.com/VLianceTool) are available:

Toolchain  | From  | Target
 --- | --- | ---
[LibRT](https://github.com/VLianceTool/LibRT) | Windows | Windows, Linux
[WebRT](https://github.com/VLianceTool/WebRT) | Windows | Web (Wasm/JS)
[DJGPP_RT](https://github.com/VLianceTool/DJGPP_RT) | Windows | DOS / OSdev
[Elf_RT](https://github.com/VLianceTool/Elf_RT) | Windows | Linux / OSdev
[LibRT(Debian)](https://github.com/VLianceTool/LibRT-Linux-Debian)| Linux | Linux, Window

### First step:
How to use:
* [Directives](https://github.com/VLiance/Cwc/wiki/Directives)
* [Variable](https://github.com/VLiance/Cwc/wiki/Variables)

### Advanced:
[Build your own Toolchain](https://github.com/VLiance/Cwc/wiki/Build-your-own-Toolchain)