# Finding: AdGuard Home Behavior

## Environment

- **Device:** Airtel/Nokia AAP321NK (Qualcomm IPQ5018)
- **OpenWrt:** `SNAPSHOT r36511+3-19ff245b92`
- **Kernel:** `6.18.52` (`aarch64_cortex-a53`)
- **Reported Total RAM:** ~375 MB

## Observed Behavior

- AdGuard Home experienced **repeated OOM-related termination** during testing.
- Even after disabling the 2.4 GHz radio (running only a single 5 GHz `VHT80` radio), uninstalling Tailscale, and switching to Ethernet for stability, AdGuard Home continued to be terminated by the Linux OOM killer when available RAM dropped to ~19.3 MiB (`19,764 kB` available out of `374,956 kB` total).
- Sanitized `dmesg` OOM excerpts (`uptime ~2d 2h`):

```text
[178061.601649] oom-kill:constraint=CONSTRAINT_NONE,nodemask=(null),cpuset=/,mems_allowed=0,global_oom,task_memcg=/,task=AdGuardHome,pid=11971,uid=853
[178061.612126] Out of memory: Killed process 11971 (AdGuardHome) total-vm:1309288kB, anon-rss:60636kB, file-rss:328kB, shmem-rss:144kB, UID:853 pgtables:280kB oom_score_adj:0
[178136.100437] oom-kill:constraint=CONSTRAINT_NONE,nodemask=(null),cpuset=/,mems_allowed=0,global_oom,task_memcg=/,task=AdGuardHome,pid=30067,uid=853
[178136.110949] Out of memory: Killed process 30067 (AdGuardHome) total-vm:1308636kB, anon-rss:60192kB, file-rss:172kB, shmem-rss:128kB, UID:853 pgtables:268kB oom_score_adj:0
```

- When AdGuard Home was terminated while acting as the primary LAN DNS resolver, client DNS resolution was disrupted.

## Notes

- Tuning options (such as stricter Go memory limits, smaller blocklists, disabling query logging, or enabling `zram-swap`) might reduce OOM frequency, but these were not verified to make multi-service operation reliable on this device.
