# What the model actually does

The word "ML" invites an expectation this project does not claim and explicitly denies. Worth getting right before you tune anything.

## It detects unusual, it does not predict

An **IsolationForest** is trained on each container's own history and flags samples that are unusual **for that container**. A threshold comparison against the latest sample decides the direction, and resources then move by one configured step, bounded by a floor and a ceiling you set.

The README states the consequence plainly: **it reacts to the newest sample rather than forecasting future demand**, and IsolationForest is the only model supported.

So:

- **It will not scale up before your nightly batch**, because it does not know the batch is coming. It will notice once the batch is running
- **"Unusual" is relative to that container.** A container that has always run hot has a high normal, and its high load is not an anomaly
- **A container with no history has no model worth the name.** Expect the first period after installation to be a learning phase, not a working one

That is a reasonable design for the problem. It is not the thing people picture when they read "with AI".

## Confidence is not probability

`min_confidence` requires the prediction to sit a given distance from the model's decision boundary before anything is applied. The README is careful about what that number is: **the distance mapped onto 0 to 100, not a probability.**

So `min_confidence: 80` does not mean "80% likely to be right". It means "only act when the sample is far from the boundary". Raising it makes the system act less often and more decisively; it does not make it more accurate.

## The data it learns from

The monitor gathers per-container CPU, memory, swap, process count, I/O, network and filesystem usage with `pct exec`, and keeps the newest **1000 cycles** in a JSON file written through a temporary file and renamed into place, so a crash cannot truncate it.

Two details that matter for the model:

**CPU is usage over the interval**, computed by differencing two `/proc/stat` readings, rather than the container's average since boot. That is the correct way to do it and not what a single reading would give you.

**I/O figures are the host's, not the container's.** `/proc/diskstats` is not namespaced, and the README says so. Do not tune on those numbers or build an alert on them believing they describe one container.

The 1000-cycle bound also sets the memory horizon: the model retrains each cycle on the full history in the file, so anything older than that has been forgotten.

## Safety around the decision

- **`dry_run: true`** logs what it would have done and calls nothing. Use it first, always
- **One step at a time**, between a floor and a ceiling. There is no jump from 1 core to 8
- **A circuit breaker** stops calling the API for a container after repeated failures until a timeout expires, so a broken container does not generate an infinite retry loop
- **A single-instance lock** created with `O_EXCL`, with stale locks from a crashed process detected by PID and reclaimed. Two model processes cannot fight over the same container

## Tuning, in the right order

1. **Run with `dry_run` for a few days** and read the log. Would you have agreed with those decisions?
2. **Set the floor and ceiling** to what the container may actually use. This bounds every mistake the model can make and is the highest-value setting
3. **Set the step size** to something you would not mind being applied at a bad moment
4. **Then adjust `min_confidence`**, upward if it acts too often

Most disappointment with this class of tool comes from tuning step 4 first. The bounds in steps 2 and 3 are what make the system safe regardless of how good the model is.

## When thresholds are the better answer

If your containers have predictable, well-understood load, the [threshold-based sibling](https://github.com/fabriziosalmi/proxmox-lxc-autoscale) does the same job with configuration you can read and no scientific Python stack. Anomaly detection earns its complexity when normal varies per container and you do not want to hand-tune each one.
