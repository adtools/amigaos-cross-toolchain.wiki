## Binary releases

- develop release procedure for source packages
- ask people to prepare packages for their favorite distro

## Testing

- run DejaGNU test for binutils
- use [vamos](https://github.com/cnvogelg/amitools) to run gcc testsuite
- use [newlib](https://sourceware.org/git/gitweb.cgi?p=newlib-cygwin.git;a=tree;f=newlib/testsuite;h=154efa45e59570e49563df8ce40512dbd3555982;hb=HEAD) tests to check libnix completeness

## Components

### Binutils

- clean up Amiga-specific code to make it easier to maintain
- finish AmigaHunk support
- fix crashes on 64-bit architecture

### Libnix

- add header files from `ixemul.library` or use `*BSD` ones
- merge *2.2* and *3.0* versions into *3.1*

#### Needs more info

- fix `amiga_bss.sc` (linker script template) to ensure that correct bss size is
  calculated
- clear `bss` section on *Kickstart 1.3*

### Ixemul

- use [vamos](https://github.com/cnvogelg/amitools) to run amiga binaries (namely `zic`) during build phase

## Dependencies

- remove dependency on libamiga-bin (need *AmigaHunk* library support in BFD)

## Examples

- Write several simple programs to illustrate some amigaos specific features.
  They'll be used as tests as well.
