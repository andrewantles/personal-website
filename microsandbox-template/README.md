# microsandbox session template

One disposable microVM per session or workflow, from the same files on Linux, macOS and Windows.

[microsandbox](https://github.com/superradcompany/microsandbox) boots OCI (Docker-style) images as lightweight VMs (virtual machines) using libkrun. Each VM has its own kernel, so it is hardware-isolated from the host and from other sessions, which a container is not. Boot takes well under a second once the image is cached.

## Files

| File | Purpose |
| --- | --- |
| `Sandboxfile` | Base config every session uses: image, CPU and memory ceilings, lifetime limits, network policy, labels, scripts. |
| `profiles/*.yaml` | Optional overlays, stacked on the base with `-p NAME`. Later files win. |
| `msbx.py` | Cross-platform launcher (Python 3.9+, standard library only). It wraps the `msb` CLI. |
| `sessions/<name>/` | Created per session: `workspace/` (mounted at `/workspace` in the VM) and `session.yaml` (the generated overlay). Git-ignored. |

## Host setup (once per machine)

| OS | Requirement | Install `msb` |
| --- | --- | --- |
| Linux | glibc 2.28+, KVM available: `/dev/kvm` exists and your user can read and write it (usually via the `kvm` group) | `curl -fsSL https://install.microsandbox.dev \| sh` |
| macOS | Apple Silicon (M1 or later) | `brew install superradcompany/tap/microsandbox` or the curl line above |
| Windows 10/11 (preview) | Windows Hypervisor Platform: `Enable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform -All` in an admin PowerShell, then reboot. This is a different feature from the Virtual Machine Platform that WSL2 uses. | `irm https://install.microsandbox.dev/windows \| iex` |

Alternatives on any OS: `uv tool install microsandbox` or `pip install microsandbox` (both provide the `msb` binary).

Then verify:

```sh
python msbx.py doctor     # runs `msb doctor` and validates the Sandboxfile
```

## Usage

```sh
# One-shot workflow: create the VM, run the command, destroy the VM (even on error or Ctrl+C)
python msbx.py session -- python -c "print('hello from a microVM')"

# Interactive session; the VM is destroyed when you exit the shell
python msbx.py session

# Stack profiles: no network, bigger VM
python msbx.py session -p offline -p large -- python /workspace/job.py

# Mount an existing project instead of a fresh empty workspace
python msbx.py session -w ./my-project -- bootstrap

# Long-lived session you drive step by step
python msbx.py up                       # prints e.g. msbx-20261217-153012-a1b2
python msbx.py exec msbx-20261217-153012-a1b2 -- pip list
python msbx.py shell msbx-20261217-153012-a1b2
python msbx.py down msbx-20261217-153012-a1b2 [--purge]

# Housekeeping
python msbx.py ls                       # every VM created from this template
python msbx.py prune [--purge]          # destroy all of them (and their workspaces)
```

On macOS/Linux you can `chmod +x msbx.py` and run `./msbx.py`. On Windows use `py msbx.py`.

Files the VM writes to `/workspace` appear on the host in `sessions/<name>/workspace/` straight away, and they stay there after the VM is destroyed. `down --purge` deletes them.

## How it works

1. **Unique name.** `msbx-<date>-<time>-<4 hex>`, so sessions never collide and sort by start time.
2. **Per-session overlay.** `msbx.py` writes `sessions/<name>/session.yaml` with the workspace mount and the labels `template=msbx` and `session=<name>`. The mount lives in YAML, not in a `-v SRC:DST` flag, because a Windows drive colon (`C:\...`) would be misread in a colon-separated flag. Relative paths in a config file resolve against that file, so the default mount is just `./workspace`.
3. **Config stack.** `msb create --file Sandboxfile [--conf profiles/X.yaml ...] --conf session.yaml --name <name>`. Each later file overrides only the fields it sets.
4. **Lifecycle.** VMs never stop on their own: there is no idle or lifetime limit (microsandbox's default). `up` leaves a VM running until you run `down`. `session` is the one-shot form: it wraps the run in `try/finally`, so `msb rm --force <name>` runs on success, failure and Ctrl+C. Use `up` instead if you want the VM to keep running. If anything is left behind, `ls` finds it and `prune` deletes everything carrying the `template=msbx` label. To add automatic shutdown later, uncomment `max_duration` / `idle_timeout` in the Sandboxfile.

## Security defaults in the Sandboxfile

- `network.policy: public`: internet access only. Private LAN (local network) ranges, loopback, link-local and cloud-metadata addresses (`169.254.169.254`) are blocked. Add `allow: [hosts...]` for deny-by-default egress, or use `-p offline` to cut the network completely.
- `security: restricted`: sets `no_new_privs` and forces `nosuid,nodev` on mounts.
- **Secrets** (commented example in the file): the VM only ever sees a placeholder. The host-side proxy swaps in the real value only on requests to the hosts you allow, so code in the VM can't exfiltrate the key.

## Customizing

- **Different image or toolchain:** change `image:` in the Sandboxfile, or add a profile like `profiles/node.yaml`.
- **New profile:** drop `profiles/<name>.yaml` containing only the fields to change, then pass `-p <name>`.
- **Setup steps:** add named shell snippets under `scripts:`. They are installed on the VM's `PATH`, so you run one by name (`-- bootstrap`).
- **Faster repeat starts:** prepare a VM once, snapshot it (`msb snap create --sandbox <name> --name ready`), and point the image at it (`image: { snapshot: "ready" }`). See [Warm Workers](https://docs.microsandbox.dev/how-to/sandboxing/warm-workers).
- **Auto-shutdown (off by default):** uncomment `idle_timeout` and/or `max_duration` in the Sandboxfile, or put them in a profile so only some sessions get them.
- **Validate after edits:** `msb check sandboxfile Sandboxfile`.

## Notes

- microsandbox is beta software, and Windows support is a preview. Tested here with `msb` 0.8.5 on Linux (config validation and the create path only, because the test host had no KVM). Not yet run on a real macOS or Windows host.
- Each VM's `cpus` and `memory` are ceilings, not reservations, so many idle sessions cost little host RAM (random-access memory).
