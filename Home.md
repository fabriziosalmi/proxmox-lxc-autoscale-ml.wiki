# LXC AutoScale ML Wiki

Three systemd services on a Proxmox host: a **monitor** that records per-container metrics to a JSON file, a **model** that reads the file and decides whether anything should change, and an **API** that carries the decision out by running `pct`.

The [documentation site](https://fabriziosalmi.github.io/proxmox-lxc-autoscale-ml/) is the reference, with nineteen pages including a FAQ, troubleshooting and a per-component breakdown. This wiki covers three things you want settled before it touches a container.

## Pages

- **[Will it run on your Proxmox](Platform-Compatibility)**: the Python version ceiling, which component stops working on PVE 9, and what to do
- **[Securing the API](Securing-The-API)**: it runs as root, executes `pct`, and authentication is off by default
- **[What the model actually does](What-The-Model-Does)**: anomaly detection, not forecasting, and what follows from that
- **[FAQ](FAQ)**

## Reference

[Getting started](https://fabriziosalmi.github.io/proxmox-lxc-autoscale-ml/guide/getting-started) · [Installation](https://fabriziosalmi.github.io/proxmox-lxc-autoscale-ml/guide/installation) · [Architecture](https://fabriziosalmi.github.io/proxmox-lxc-autoscale-ml/guide/architecture) · [Configuration](https://fabriziosalmi.github.io/proxmox-lxc-autoscale-ml/reference/configuration) · [API endpoints](https://fabriziosalmi.github.io/proxmox-lxc-autoscale-ml/reference/api-endpoints) · [Metrics](https://fabriziosalmi.github.io/proxmox-lxc-autoscale-ml/reference/metrics) · [Troubleshooting](https://fabriziosalmi.github.io/proxmox-lxc-autoscale-ml/guide/troubleshooting)

## Two facts to start from

**On Proxmox VE 9 the model does not run.** PVE 9 ships Python 3.13, and the pinned `numpy`, `pandas` and `scikit-learn` do not support it. The API and the monitor run; the component that makes decisions does not. See [Will it run on your Proxmox](Platform-Compatibility).

**The API runs as root and authentication is off by default.** It exists to execute `pct`, which requires root, and its endpoints include snapshot rollback and clone deletion. Binding it to `127.0.0.1` is not optional hardening, it is the configuration. See [Securing the API](Securing-The-API).

## Rehearse before you commit

```yaml
dry_run: true
```

The model logs the decision it would have taken and calls nothing. Run a few days like that and read the log: it tells you whether the thresholds suit your workload, at no risk. It is the cheapest step available and the one most likely to be skipped.
