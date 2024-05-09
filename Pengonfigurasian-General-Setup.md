### Dinonaktifkan
1. `Compile the kernel with warnings as errors`
2. `Automatically append version information to the version string (NEW)`
3. `System V IPC`
4. `POSIX Message Queues`
5. `Enable iteu syscalls (NEW)`
6. `Auditing support`
7. `Timers subsystem`

   - `Old Idle dynticks config`
   - `High Resolution Timer Support`
8. `Preemption behaviour defined on boot`
9. `CPU/Task time and stats accounting`

   - `BSD Process Accounting`
   - `Export task/process statistics through netlink`
10. `CPU isolation`
11. `Control Group support`
12. `Initial RAM filesysten and RAM disk (initramfs/initrd) support`

    - `Support initial ramdisk/ramfs compressed using gzip (NEW)`
    - `Support initial ramdisk/ramfs compressed using bzip2 (NEW)`
    - `Support initial ramdisk/ramfs compressed using LZMA (NEW)`
    - `Support initial ramdisk/ramfs compressed using XZ (NEW)`
    - `Support initial ramdisk/ramfs compressed using LZO (NEW)`
    - `Support initial ramdisk/ramfs compressed using LZ4 (NEW)`
13. `Kexec and crash features`
    - `Enable kexec system call`
    - `kernel crash dumps`
### Diubah
1. `Kernel compression mode (Gzip)`

   - `ZSTD`
2. `Timers subsystem`

   - `Timer tick handling (Periodic timer ticks (constant rate, no dynticks))`

      - `Periodic timer ticks (constant rate, no dynticks)`
3. `Preemption Model (No Forced Preemption (Server))`

   - `No Forced Preemption (Server)`
4. `Kernel log buffer size (16 => 64KB, 17 => 128KB)`

   - `16`
5. `CPU kernel log buffer size contribution (13 => 8 KB, 17 => 128KB)`

   - `15`
### Tidak Diubah
1. `Namespaces support`
2. `Preserve cpio archive mtimes in initramfs (NEW)`
3. `Compiler optimization level (Optimize for performance (-02))`
4. `Profiling support`