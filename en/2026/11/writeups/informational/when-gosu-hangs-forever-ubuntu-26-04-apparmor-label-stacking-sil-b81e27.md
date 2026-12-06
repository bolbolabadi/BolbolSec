# When gosu Hangs Forever: Ubuntu 26.04 AppArmor Label Stacking Silently Drops Go Runtime Signals

![When gosu Hangs Forever: Ubuntu 26.04 AppArmor Label Stacking Silently Drops Go Runtime Signals](when-gosu-hangs-forever-ubuntu-26-04-apparmor-label-stacking-sil-b81e27.png)

A host kernel upgrade to Ubuntu 26.04 kernels from 7.0.0-41 onward reportedly changes how containerd composes AppArmor profiles, stacking the container profile on top of an inherited one instead of replacing it. Under the resulting composite label, signals sent between threads of the same process can vanish silently — no apparmor="DENIED" record, no EPERM, EINVAL or ESRCH returned to the sender. Go's whole-process privilege-drop implementation depends on exactly that mechanism: setuid(2), setgid(2) and setgroups(2) only change the calling thread, so the Go runtime stops the world and signals every other thread to perform the credential change in parallel. When those signals are dropped, the runtime spins forever. The result is a gosu process pinned at full CPU with no child process, no exit code, and a container that never becomes ready — a pre-execution denial of service rather than a security vulnerability with an assigned identifier.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=when-gosu-hangs-forever-ubuntu-26-04-apparmor-label-stacking-sil-b81e27)

#gosu #AppArmor #Ubuntu26_04 #GoRuntime #ContainerSecurity #LinuxKernel