# ChaOS
ChaOS is (or hopes to be) a unix-like POSIX-compliant self-hosting x86-64 operating system (and bootloader) designed and developed from scratch.


Note: BarrelOS is an older attempt that contains more features but has a horrendous codebase and coding style. Features are being ported to chaOS.


## Build Instructions
Requires: nasm gcc ld make
Running ``make`` in root directory will generate a build/ directory with chaos.img
chaos.img can be run in qemu/bochs/vm or be burnt to live media and booted on real hardware (see makefile for qemu flags)

# Feature Parity TODO (vs barrelOS)

## Kernel core
- [ ] IDT + interrupt handling (idt.c, isrs.asm, interrupt_handlers.c)
- [ ] VMM - kmalloc, kfree, mmap, page fault handler
- [ ] Complete PMM - pmalloc and pfree (init_pmm exists but allocation is unimplemented)

## Process model
- [ ] Task management - process structs, ELF loader, exec
- [ ] Scheduler - preemptive, with fork, exec, block, unblock, yield
- [ ] Syscall dispatch - int 0x80 routing to handlers (read, write, mmap, fork, exec)

## Drivers
- [ ] Timer (PIT/IRQ0) - drives scheduler tick
- [ ] Keyboard (IRQ1)
- [ ] PCI enumeration - needed to discover NVMe controller
- [ ] NVMe - block device driver

## Filesystem layer
- [ ] VFS - vnode tree with open/close/read/write/stat/seek/mount/readdir
- [ ] ext2 - read files from disk
- [ ] tmpfs - in-memory filesystem
- [ ] devfs - /dev device node layer

## Userspace / libc
- [ ] crt0 - C runtime entry point (_start)
- [ ] syscall wrappers (syscalls.asm) - asm shims into kernel
- [ ] stdio - printf, puts, etc.
- [ ] stdlib - malloc, free
- [ ] string - memcpy, strlen, etc.
- [ ] shell (with builtins)

# Future TODO

## Bootloader
- [x] e820 memory mapping
- [x] Elf loader
- [x] GDT and long mode

## Userspace / applications (for self-hosting)
- [ ] Init process
- [ ] cat/less
- [ ] text editor
- [ ] assembler
- [ ] linker
- [ ] C compiler

## Other
usb driver  
kernel selection in bootloader  
graphics driver? opengl? :/  
audio driver?  
audio file playback (decode wav,mp3,etc)  
mouse driver  
network driver  
networking libraries?  
wget? basic html browser? (with url clicking?)  
image editor (encoding for png,jpg,bmp,gif?)  