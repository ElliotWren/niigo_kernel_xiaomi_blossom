# KernelSU v3.3.2 kernel port for Redmi 9A

Target:
- Device: Redmi 9A (dandelion), MediaTek MT6765
- Kernel: Linux 4.19.325
- Base KernelSU tree: xxKSU v3.3.1-xx-20261207-42423a37
- Official KernelSU release: v3.3.2 (kernel version 32767)
- UAPI: 7

## Kernel-side source changes

Official upstream UID policy update:
- tiann/KernelSU commit 825a389b6880bfdd483ab80e2d5949d0456162e0

Linux 3.0 through 7.4 and Unity-build adaptation:
- doubledashdot/sKernelSU commit 86f62601a1584729797e72ca97edce5f0d4e9040

The downstream adaptation carries the UID policy snapshot and change-notification implementation while replacing APIs unavailable on older kernels:
- u64_to_user_ptr is replaced with a uintptr_t user-pointer conversion.
- anon_inode_getfd is replaced with get_unused_fd_flags, anon_inode_getfile, and fd_install.
- The compound literal in the policy snapshot path is replaced with field assignments.
- The upstream fsnotify mark cleanup hunk is not applied because xxKSU replaces that observer with its inode_rename-based package observer.

The port updates:
- kernel/include/uapi/supercall.h (UAPI 7 and ioctl 24/25)
- kernel/ksu.c (Unity includes for uid_policy)
- kernel/manager/manager_identity.h (READ_ONCE and synchronized setter)
- kernel/manager/throne_tracker.c (manager UID change notification)
- kernel/policy/allowlist.c and allowlist.h (shared UID policy mutex, generation tracking, snapshot)
- kernel/policy/uid_policy.c and uid_policy.h (snapshot and event FD implementation)
- kernel/supercall/dispatch.c (snapshot and event FD ioctl dispatch)

xxKSU-specific package observer, manager extensions, kernel hooks, and local reboot hook are retained.

## Build workflow

1. build-dandelion.yml prepares the source archive and validates UAPI 7.
2. build-kernel-419325.yml selects the latest successful source-preparation run from this branch.
3. The build changes the compile-time KernelSU version to 32767 and verifies the compiled object string.
4. The kernel image must compile successfully before any device flash.


The source preparation workflow dispatches the kernel compile workflow only after a successful source archive upload.
