# Will it run on your Proxmox

## The short answer

| Your host | Monitor | API | Model |
| --- | --- | --- | --- |
| **Proxmox VE 8** (Debian 12, Python 3.11) | yes | yes | **yes** |
| **Proxmox VE 9** (Python 3.13) | yes | yes | **no** |

PVE 8 is where it was developed and tested. On PVE 9 the pinned `numpy`, `pandas` and `scikit-learn` do not yet support Python 3.13, so the component that makes the decisions is the one that stops.

The supported range is **Python 3.10 to 3.12**.

## What "the model does not run" means in practice

The other two services keep working, which is worth understanding rather than assuming everything is broken:

- **The monitor** keeps collecting metrics into the JSON file. Your history keeps accumulating
- **The API** keeps serving, so `pct` operations, the health check and the Prometheus metrics all work
- **Nothing scales**, because nothing is deciding

So on PVE 9 you have a metrics collector and a control API with no autoscaler in between. That is a legitimate thing to run, and it is not what you installed it for.

## Options if you are on PVE 9

1. **Wait for the dependencies.** The blocker is upstream: `numpy`, `pandas` and `scikit-learn` supporting 3.13. This is not a fix that has to happen in this project
2. **Run the model in a Python 3.12 virtualenv**, if you are comfortable managing that outside the packaged install. The model is a separate service reading a file and calling an HTTP API, so it does not have to share the host's interpreter
3. **Run the model elsewhere.** Same reasoning: it needs the metrics file and network access to the API. It does not need to be on the Proxmox host
4. **Use the threshold-based sibling instead.** [proxmox-lxc-autoscale](https://github.com/fabriziosalmi/proxmox-lxc-autoscale) does not carry the scientific Python stack, so the version ceiling does not apply. If your workload is well served by thresholds, and many are, it is the simpler answer

## Before you upgrade to PVE 9

Check this page first. An in-place Proxmox upgrade silently turning off your autoscaler, while the monitor and API keep reporting healthy, is exactly the kind of failure that gets noticed weeks later when a container runs out of memory.

If you do upgrade, either move the model somewhere with a supported Python, or disable its service deliberately so nobody is misled by a stopped unit they did not stop.

## Other requirements

- **Debian-based Linux**, which Proxmox is
- The Python dependencies are installed by `install.sh` and listed in `requirements.txt`: Flask, requests, scikit-learn, pandas, numpy, aiofiles, PyYAML, psutil, aiohttp, and optionally prometheus-client

## About the installer

```bash
curl -sSL https://raw.githubusercontent.com/.../install.sh | bash
```

That pipes a remote script into a root shell on a hypervisor. It is the convenient path and it is worth being deliberate about: read [`install.sh`](https://github.com/fabriziosalmi/proxmox-lxc-autoscale-ml/blob/main/install.sh) first, or download it, read it, then run it. On the machine that hosts your containers, one extra minute is cheap.
