# AAP321NK OpenWrt Test Report Template

Use this template to submit new observations for the Airtel/Nokia AAP321NK.
**Sanitize all logs before submitting** (remove passwords, keys, MACs, serial numbers, and WAN IPs).

## 1. Environment

- **Date of test:** YYYY-MM-DD
- **Device / Hardware revision:** Airtel/Nokia AAP321NK (confirm if any board differences exist)
- **Stock firmware version:** (e.g., `AAP321NK_R_3.0`)
- **OpenWrt build / snapshot:** (exact version string, e.g. `SNAPSHOT r...`)
- **Kernel version:** (output of `uname -r`)
- **Boot / test environment:** (e.g., initramfs / snapshot build)

## 2. Resource Baseline

- **Total reported RAM (`free -m`):**
- **Overlay free space (`df -h /overlay`):**
- **Swap / zram enabled?:** Yes / No (size if yes)

## 3. Active Services & Packages

List the main services running during the test:
- [ ] `ath11k` Wi-Fi (2.4 GHz / 5 GHz)
- [ ] LuCI (`uhttpd`)
- [ ] AdGuard Home (note `memlimit` / `gc` settings if set)
- [ ] Tailscale
- [ ] Other:

## 4. Observed Behavior

- **Memory usage (`free -m`):**
- **OOM events (`dmesg | grep -i oom`):**
- **Uptime before failure (if any):**
- **Summary of issue or stability result:**

## 5. Sanitized Logs (Optional)

```text
Paste sanitized dmesg / logread excerpts here.
```
