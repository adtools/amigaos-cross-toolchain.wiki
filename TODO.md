### Binary releases

- make build process prefix friendly, so it can nicely coexist with files in `/usr`
- develop release procedure for source packages
- ask people to prepare packages for their favorite distro

### Testing

- run DejaGNU test for binutils
- use [vamos](https://github.com/cnvogelg/amitools) to run gcc testsuite

### Components

#### Libnix

- Fix `amiga_bss.sc` (linker script template) to ensure that correct bss size is
  calculated.
- Clear `bss` section on *Kickstart 1.3*.
- Upgrade to *libnix 2.2*.
- Merge *2.2* and *3.0* versions into *3.1*.
- Support *gcc 3.x* constructor and destructor attributes:
  `__CTOR_LIST__`, `__DTOR_LIST__`

#### Ixemul

- Use [vamos](https://github.com/cnvogelg/amitools) to run amiga binaries (namely `zic`) during build phase.

#### Binutils

- Fix crashes on 64-bit architecture.

#### Tools

- Fix *hunk2aout* utility or rewrite it.

### Dependencies

- remove dependency on libamiga-bin (need *hunk2out* to do that)
- move fd2sfd to [adtools](https://github.com/adtools)

### Examples

- Write several simple programs to illustrate some amigaos specific features.
  They'll be used as tests as well.
