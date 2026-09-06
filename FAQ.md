# FAQ

### Nothing is scaling. Where do I look?

In order: is `dry_run` still on, is the model service running, is there enough history in the metrics file, and is the API reachable and healthy (`/health/check`). On **Proxmox VE 9 the model does not run at all**, while the monitor and API keep working and look healthy: see [Will it run on your Proxmox](Platform-Compatibility).

### Does it work on Proxmox VE 9?

Partly. The monitor and the API do, the model does not: PVE 9 ships Python 3.13 and the pinned `numpy`, `pandas` and `scikit-learn` do not support it. Supported range is 3.10 to 3.12.

### Will it scale up before my nightly job runs?

No. It reacts to the newest sample rather than forecasting, so it notices load once the load exists. For a known schedule, a cron job that sets the resources ahead of time is the honest answer.

### What does `min_confidence` mean?

The distance of the prediction from the model's decision boundary, mapped onto 0 to 100. **Not a probability.** Raising it makes the system act less often, not more accurately.

### Why is the API running as root?

Because `pct` requires root, and the API exists to run `pct`. That is why binding it to `127.0.0.1` and turning authentication on matter more here than they would for an ordinary service. See [Securing the API](Securing-The-API).

### Is authentication on by default?

No. API keys are supported, sent as `X-API-Key` and compared in constant time, with `/health/check` and `/metrics` exempt, and it is off until you turn it on. On a root API that can delete and roll back containers, turn it on.

### The I/O numbers look wrong

They are the host's. `/proc/diskstats` is not namespaced, so per-container I/O reflects the host's disks. The README documents this. Do not tune or alert on those figures.

### Can it resize disks?

`/scale/storage/increase` exists, but nothing calls it automatically. Disk growth is a manual operation through the API, by design: it is not an action to take on an anomaly.

### Can it migrate containers between nodes?

No. Out of scope.

### How much history does it keep?

The newest 1000 cycles. The model retrains each cycle on what is in the file, so that is also its memory: older behaviour has been forgotten.

### Can I run the model on a different machine?

In principle yes: it reads the metrics file and calls the API over HTTP. That is also the workaround for the Python 3.13 ceiling on PVE 9.

### What is the difference from the other two autoscalers?

[proxmox-lxc-autoscale](https://github.com/fabriziosalmi/proxmox-lxc-autoscale) scales LXC containers on thresholds you configure. This one scales LXC containers on per-container anomaly detection. [proxmox-vm-autoscale](https://github.com/fabriziosalmi/proxmox-vm-autoscale) scales virtual machines over SSH. If thresholds fit your workload, the simpler tool is the better tool.

### How do I uninstall it?

`uninstall.sh` ships in the repository, and the documentation has a page for it. Removing the services stops the scaling; it does not revert resources already applied to containers.
