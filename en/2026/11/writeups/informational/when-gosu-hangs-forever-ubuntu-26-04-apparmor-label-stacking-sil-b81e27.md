# When gosu Hangs Forever: Ubuntu 26.04 AppArmor Label Stacking Silently Drops Go Runtime Signals

![When gosu Hangs Forever: Ubuntu 26.04 AppArmor Label Stacking Silently Drops Go Runtime Signals](when-gosu-hangs-forever-ubuntu-26-04-apparmor-label-stacking-sil-b81e27.png)

## The symptom that looks like everything except what it is

The report that started this investigation describes a CI pipeline going entirely red. A Kubernetes pod starts, the entrypoint is a privilege-dropping wrapper invoking a Hadoop storage tool, and the service simply never comes up:

```
gosu appuser /opt/hadoop/bin/hdfs namenode -format
```

The log shows a readiness loop that ends the same way every time:

```
waiting for NameNode on namenode:8020 ...
attempt 1/30: connection refused
attempt 2/30: connection refused
...
attempt 30/30: connection refused
[FAIL] NameNode never became ready
```

At first glance this is a familiar triage menu: a broken image, a bad Hadoop install, a too-short timeout, or an orchestration or cluster version mismatch. Each guess fails on inspection. The same image is green in other CI jobs, so the image is fine. The probe retries for a period long enough for a JVM to start, and the failure is permanent rather than slow, so the timeout is fine. Every other pod on the cluster behaves normally, so the orchestrator and cluster are fine.

The dividing line is that one fact: *the same image works elsewhere*. The difference is the host context in which the image runs.

Two more anomalies inside the affected pod point the same way. `java -version` returns rc=0. A `su - appuser -c '...'` probe does reach the JVM — it fails quickly with a `ConnectException` because nothing is listening on port 8020, but the JVM launches. The JVM is healthy, the Hadoop command can be invoked, and only `gosu` fails to launch anything. The difference between `su` and `gosu` is the whole story.

## What an observer actually sees

The described failure state is narrow and unusual:

- The `gosu` or container process stays alive.
- CPU utilisation climbs to a high level.
- No child process is created.
- No `apparmor="DENIED"` entry appears in the audit log.
- The operation never produces an exit status.
- Readiness probes fail indefinitely, which can cascade into repeated startup attempts and CI-wide failures.

The missing `DENIED` record is the diagnostic hinge. A permission problem that AppArmor records is a solvable problem. A permission problem that leaves no trace is what forces the investigation downwards into the kernel's signal handling.

## The three-link chain

### Link one: AppArmor profile stacking

Ubuntu 26.04 kernels starting at `7.0.0-41` reportedly altered the AppArmor behaviour for profiles delivered by containerd. Instead of overriding the inherited profile with a fresh one, the runtime now *stacks* the containerd-supplied profile on top of the inherited profile, yielding a composite label of the form:

```
cri-containerd.apparmor.d//&unconfined
└── inherited    └── stacked
```

The externally observable consequence attributed to this composite label is that a signal sent between two threads of the same process can be silently discarded. There is no denial logged, and the sending thread receives none of `EPERM`, `EINVAL` or `ESRCH`. The signal simply never arrives, and the receiving thread is unaware.

The source is explicit about the limits of this claim: the precise kernel-side path responsible for the dropped signal is upstream's to fix and to document. What can be confirmed from outside is the behavioural signature — intra-process thread-to-thread signal delivery disappears under the stacked label.

### Link two: Go's credential syscalls are inherently a group operation

Linux `setuid(2)`, `setgid(2)` and `setgroups(2)` operate on the *calling thread's* credentials, not on the process as a whole. To deliver the semantics callers expect — a whole process dropping privilege — the syscall must be issued on every thread in the thread group.

The Go standard library routes these three syscalls through a special path. In `src/syscall/syscall_linux.go`, the single-threaded form looks like this:

```go
// Setuid sets the Unix user ID of the current process.
func Setuid(uid int) (err error) {
	_, _, e1 := Syscall6(sys_SETUID, uintptr(uid), 0, 0, 0, 0, 0)
	if e1 != 0 {
		err = errnoErr(e1)
	}
	return
}
```

On Linux this is replaced by the `AllThreadsSyscall` variant, and the accompanying comment names the mechanism outright: it is *provided by runtime.syscall_runtime_doAllThreadsSyscall which stops the world and invokes the syscall on each OS thread*. The implementation lives in `src/runtime/os_linux.go`:

```go
func syscall_runtime_doAllThreadsSyscall(syscall uintptr, nargs, arg1, arg2, arg3 uintptr) {
	...
	// Signal every other thread, where they will execute perThreadSyscall
	// from the signal handler.
```

That comment is the crux. The runtime broadcasts a signal to every other OS thread and expects each of them to run the credential change from a signal handler, then waits for all of them to report back. The whole design rests on intra-process signal delivery functioning.

### Link three: the lost signal becomes a spin

Put the two together and the failure follows mechanically. The Go runtime stops the world, signals the remaining threads, and waits for acknowledgements that will never arrive because the stacked AppArmor label caused those signals to be dropped. The runtime spins at full CPU, the privilege transition never completes, and `execve` of the intended target program is never reached. `gosu` never becomes `hdfs namenode -format`; it becomes an infinite wait.

`su` is unaffected because it does not rely on Go's thread-group signal broadcast. That is precisely why the `su` probe in the affected pod succeeds.

## Why this is an availability problem, not a vulnerability

The impact is availability. There is no evidence in the material of privilege escalation, arbitrary code execution, data disclosure, or a bypass of an intended AppArmor denial. The target program never starts, so the failure mode is a denial of service *before execution*.

The trigger conditions are entirely environmental rather than adversarial:

- Ubuntu 26.04.
- A kernel version beginning with `7.0.0-41`.
- Container execution managed by containerd.
- Stacked AppArmor profiles producing the composite label.
- A Go-based credential-changing wrapper, demonstrated with `gosu`.

No attacker interaction, malicious input or adversary-controlled payload is described. That makes the failure deterministic and condition-dependent — an operational reliability defect that happens to be a security-relevant availability issue, not an actively exploitable flaw. Someone with influence over host upgrades, container runtime configuration or workload placement could in principle weaponise it to impair availability, but no such path is documented in the source material.

## What is confirmed, and what remains unconfirmed

Directly implicated:

- `gosu`.
- The AppArmor profile-stacking behaviour described for Ubuntu 26.04 kernels from `7.0.0-41` onward.
- containerd-managed AppArmor profile handling.
- Go runtime implementations that use `AllThreadsSyscall` for Linux credential changes.

Plausible but not established by the evidence:

- Other Go applications performing whole-process credential changes through the same runtime path.
- Other container runtimes or orchestrators that produce the same AppArmor composition.
- Ubuntu 26.04 kernel patch levels beyond the stated threshold.

No specific `gosu` release, Go release, containerd release or distribution package version is identified in the material, and the source does not pin the exact upstream commit, affected kernel source file or fixed build. Those gaps matter: assigning a CVE, a severity score or a fixed-version boundary from this material alone would be manufacturing precision that does not exist.

## Consequences for the surrounding platform

Beyond the individual pod, the operational footprint is wider than it looks:

- Containers launched through `gosu` may hang during startup or during job execution.
- Readiness and liveness probes fail indefinitely rather than failing fast.
- CI pipelines can fail across every workload that shares the affected combination.
- Repeated health checks generate additional load without resolving the hang.
- Scheduled jobs can retain workers, processes and volumes until an external timeout or cleanup path terminates them.

The silent nature of the failure compounds this. There is no `DENIED` line to grep for, and no exit code to surface in the container status. Operators are left with a busy CPU and a missing child process, which in practice resembles a hung application rather than a platform regression.

## Practical responses

The source excerpt does not provide a complete, validated mitigation list or an upstream fixed kernel version. Working strictly from the causal chain, the available options are:

1. **Move to a kernel where the AppArmor profile-stacking behaviour is corrected.** The exact fixed build is not stated in the material, so the status has to be confirmed with the relevant Ubuntu or upstream maintainers before a build is selected.
2. **Stop using `gosu` for privilege dropping on affected hosts.** A mechanism that does not depend on Go's `AllThreadsSyscall` synchronisation path avoids the trap entirely; the material indicates `su` continues to work, though substituting `su` changes operational semantics and should be validated against the target image and required environment.
3. **Run the workload under an AppArmor configuration that avoids the affected composite label.** A tailored container profile or a different host security configuration may qualify, but the excerpt describes no supported profile syntax and does not prove that every non-stacked configuration is safe.
4. **Change the container runtime or deployment path** so that containerd does not generate the affected profile composition, where the platform supports it. No configuration procedure is given in the source.
5. **Add bounded startup timeouts and cleanup** so a hung `gosu` process cannot indefinitely retain resources. This constrains the blast radius; it does not repair the underlying interaction.
6. **Confirm the trigger before making broad changes.** Comparing `gosu` behaviour with `su` on the same host, checking for a high-CPU process with no children, and inspecting AppArmor labels and audit logs all help. The absence of `DENIED` records is part of the signature — it is not evidence that nothing AppArmor-related is going on.


#gosu #AppArmor #Ubuntu26_04 #GoRuntime #ContainerSecurity #LinuxKernel