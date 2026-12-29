# Blood Vitals dashboard guide

[Quick start and CLI commands](README.md#quick-start)

## Blood OS performance

Press **5** in the dashboard to see compositor CPU usage, the redraw p95 upper bound and the number of redraws over budget in the GPU header. On Linux, Vitals queries the running Blood OS desktop in the background while this view is open. If the desktop is unavailable, the usual GPU display remains available.

Use `vitals perf` for detailed timing and Wayland buffer imports, `vitals perf --watch` for a live display, or add `--json` for machine-readable output. These commands use `blood-os perf` on PATH. Refresh misses are estimates and cursor timing ends at framebuffer submission.

### Performance history

On Linux press **h** to see the last 24 hours, or click **History** at the top of a wide terminal. Use **←** and **→** to select an hour in UTC. Press **Esc** to return to the previous view. **Space** pauses dashboard refreshes. The Blood OS recorder runs independently.

Each chart runs from oldest to newest and scales to its own peak. The first and last hours can be partial. A dot means no observations. The displayed values show the selected hour's mean redraw time, percentage of redraws over budget, mean pointer and scroll dispatch times, mean desktop CPU and mean system RAM use. At 18 rows or taller the dashboard also shows the desktop's mean resident memory (RSS). When the running desktop changes within an hour, Vitals combines the readings using each metric's observation count.

Vitals runs `blood-os perf history --last 24h --json` in the background once a minute while this view is open. Use that command to inspect the original hourly records. An unavailable report can mean the Blood OS command on PATH predates history support.

## Managed applications on Blood OS

On Linux press **a** or click **Apps** to see applications launched by the Blood OS session manager. Vitals reads `blood-os resources --managed --json` about once per second while this view is open. Older CLIs fall back to the standard report. Applications started outside the managed session may appear only in Monitor.

The list shows window activity, CPU weight, CPU use and memory. A CPU reading of 100% means one logical core. A dash means the value is unavailable or still needs a second sample. A question mark means the scheduler could not verify the CPU weight. Use **↑/↓** or the wheel to select an app. Press **Enter** to see its processes, parent PIDs, windows, spaces, effective/requested weight and memory protection. **Low** is the cgroup's best-effort memory protection under contention. **RSS** indicates a process-based estimate that can count shared pages more than once.

On wide terminals **Protected** shows the memory.low setting. Names and icons use terminal text. Same-user services such as terminal servers can inspect live groups on an unlocked native Blood desktop. **x** then **y** requests a graceful exit through `blood-os apps stop` using the selected launch ID. Save work first. Missing or partial process lists stay read-only. Vitals never sends a force-kill from this view.

## Dashboard controls

Press **?** or **F1**, or click **? Help** in the footer, to open the keyboard and mouse guide. Press Esc or click anywhere to close it. Hover over a chart, row, sortable heading or process action to highlight it and see its description in the footer. Hover hints require a terminal that reports pointer motion.

| Key | Action |
| --- | --- |
| 1 / 2 / 3 / 4 / 5 / 6 / 7 | Expand CPU, RAM, disk, network, GPU, ANE or whole-system power |
| ← / → | Browse CPU cores or disk mounts. Scrolling over the expanded chart also works |
| Tab | Cycle through Monitor, Storage and, on Linux, Apps |
| a | Open or leave Apps on Linux |
| d | From the Disk chart, scan the selected mount in Storage |
| ↑ / ↓ then Enter in Storage | Select a mount or directory and scan it. You can also click a row to select it and click again to open |
| Esc or ← in Storage | Cancel the scan, go up one level or return to Monitor from the mount list |
| 0 | Return to the overview |
| + / − | Change the window between 30, 60 and 300 active samples |
| Space | Freeze or resume sampling |
| ↑ / ↓ or k / j | Follow a process across ranking changes |
| Home | Follow the highest-ranked row |
| Enter | Inspect the selected process and its CPU history |
| / | Filter by name or PID, then Enter to keep |
| Esc | Back out of inspection, focus or filtering |
| s | Cycle CPU, resident memory and PID sort |
| i | Reverse wheel and trackpad scrolling for this run |
| q | Quit from the dashboard |

Click a metric card to expand it and click the chart to go back. In the expanded CPU chart, the wheel scrolls through cores. Click LIVE or HOLD to toggle sampling.

At all terminal widths, wheel and trackpad scrolling are reversed by default, including when browsing CPU cores. Tap **Scroll reversed** in the compact footer or press `i` to switch directions for this run. Keyboard navigation keeps its usual direction.

## Process actions

Click PID, CPU or RSS to sort. Scroll slowly to move one row at a time or swipe quickly to accelerate. Reversing direction, clicking or pressing a key cancels queued movement.

Click a process to select it and click again to inspect it. You can click an action in the inspection view or use a shortcut on the selected row.

| Key | Action |
| --- | --- |
| x | Request a graceful exit (SIGTERM) |
| f | Force kill (SIGKILL) |
| t / r | Suspend (SIGSTOP) or resume (SIGCONT) |
| [ / ] | Decrease or increase the nice value by one, from −20 to 19 |

**Press y to confirm a process action after the prompt appears.** Any other key cancels. Force kill prevents cleanup. A lower nice value gives the selected thread higher scheduling priority and usually requires extra privileges. Linux applies nice changes to the process leader. Space only pauses dashboard sampling.

Vitals protects itself and PID 1. It checks the process name and kernel start time again before acting, and verifies the previous nice value for priority changes. The check and action are separate system calls. Operating system permissions apply. On macOS, processes with restricted task information can show an unknown state (`?`) and zero CPU, thread and memory values.

## Reading the graphs

The first snapshot uses two samples roughly 250 ms apart. The dashboard then samples about once per second and keeps up to 300 readings in memory. Pauses leave no gap in the graphs. The next rate averages across the pause. Dots mark unfilled columns or missing GPU, system power and ANE readings. A low colored bar marks a measured zero. Each column shows the peak of the available readings when multiple samples share it.

System CPU excludes idle time and, on Linux, I/O wait. Process CPU uses 100% per logical CPU and can exceed 100%. CPU and RAM charts use a 100% scale that expands for multithreaded processes. RAM usage is total minus available. On macOS, Vitals estimates available memory from free and file-backed pages, counting speculative pages once. Disk and network charts scale to the visible peak and combine both directions. Focus either chart for separate rates.

Network totals exclude loopback and can count traffic across multiple virtual interfaces. macOS disk totals come from IOKit block storage drivers. Linux disk totals use whole devices in /sys/block, skipping loop, RAM, zram, device mapper and md layers. Missing counters can appear as zero. Process names use printable ASCII and labels may be clipped on narrow screens.

## JSON units and fields

JSON exposes CPU in tenths of a percent, memory in KiB, and throughput in bytes per second. Linux process start and CPU ticks use procfs units. On macOS, `start` is microseconds since the Unix epoch and `ticks` is cumulative user and system CPU time in nanoseconds.

Each entry in `core_ids` identifies the logical CPU for the corresponding entry in `cores_tenths`. Linux also provides `hardware.mhz` in this order. IDs may have gaps. On macOS the clock list is empty. A newly online CPU shows zero utilization until it has two consecutive samples.

The JSON `hardware` object contains sensor values. Missing GPU usage is null. CPU clocks use MHz, die temperature uses millidegrees Celsius, and system power uses milliwatts.

## Hardware and screen size

| Environment | Support |
| --- | --- |
| Arch Linux ARM with Aurora Linux on Apple M1 | Tested, including GPU and ANE detection |
| Other Linux systems | Untested. Vitals requires readable procfs. Optional hardware readings depend on sysfs and driver support. |
| macOS 27.2.1 on Apple M5 | Tested, including GPU, ANE power and battery telemetry |
| Other Macs | Untested. Hardware counters vary by model and macOS release. |
| Windows | Unsupported |

Below 64 columns, the overview stacks the charts above the scrolling process list. The compact GPU tile shows utilization or resident GPU memory labeled **RAM**. **SYS** shows whole-system power when available.

At 80 columns the overview includes the GPU tile. At 108 columns a side panel adds per-core activity and clock speeds. Taller terminals show additional memory and throughput details. Process columns adapt to the space left after the panel.

## GPU and system power

Press **5** or run `vitals gpu` to inspect the GPU. When a driver reports utilization, the GPU chart shows that percentage. On Aurora, if utilization is unavailable, the chart labeled RAM shows the sum of resident system memory reported by visible DRM clients. A flat memory graph can accompany a busy GPU.

On macOS, IOKit supplies GPU utilization and shared system memory (`hardware.gpu_shared_bytes`) when available. `hardware.gpu_mw` gives GPU power in milliwatts on supported systems. Whole-system power comes from the battery driver’s `SystemLoad` reading and can be unavailable on desktops.

On Aurora, the expanded view lists clients by resident memory. Use `vitals gpu` for the full list. Each row shows a process holding the client, its DRM client ID, resident RAM and allocated memory. A process can have several clients. Multiple descriptors for the same client count once, including descriptors inherited across processes. Vitals shows the first holder it finds.

Vitals reads Aurora data from accessible Linux `/proc/<pid>/fdinfo` entries. Permissions and short-lived processes can limit coverage. Different clients can share buffers, so the sum can exceed unique physical memory. Missing resident counters make the aggregate unavailable. In `vitals --json`, see `hardware.gpu_clients` for raw byte counts and `hardware.gpu_busy_percent` for utilization. A null percentage means the driver supplied no reading.

Press **7** for whole-system power history or run `vitals power` for a single reading. In layouts of 64 columns or more, the overview adds the power card when the sensor is available and there are at least 112 columns with ANE or 96 without it. The reading includes the whole machine. Press **0** to return to the overview.

Vitals displays one DRM device, preferring a GPU with a `gpu_busy_percent` counter. It reads VRAM usage from `mem_info_vram_*` when available. If the NVIDIA driver lacks a utilization counter, Vitals runs `nvidia-smi` once per sample for the selected PCI device to read utilization and VRAM. Keep `nvidia-smi` on your `PATH` for these readings.

## Apple Neural Engine

Press 6 for ANE history or run `vitals ane`. At 96 columns and wider the overview adds an ANE tile when detected.

On macOS, `ane.power_mw` measures average power over the sample interval. Vitals uses Apple’s private IOReport API and [known AppleCLPC counter IDs](https://github.com/vladkens/macmon/blob/main/src/clpc.rs) for macOS 27. Other versions, unknown drivers and missing counters yield null power readings. Apple can change these interfaces. Power does not indicate a utilization percentage or job count.

On Linux, the driver exposes cumulative busy nanoseconds and jobs in `/sys/class/accel/accel*/device/ane_stats`. Vitals divides the changes by elapsed time to estimate utilization and jobs per second. Zero means the counters did not advance. Missing or reset counters give unavailable rates. JSON includes the raw counters, utilization in tenths of a percent, and jobs per second in tenths under `.ane`.

### Blood ANE service

On Linux, `vitals ane` includes the running per-user Blood ANE service's
latest counters when available. Hardware counters cover the whole device.
The service line counts successful requests, errors, active and waiting
clients, peak accepted queue depth, last processing time in microseconds,
cache hits and misses, and resident models since the service started.
Reading the snapshot does not activate the service.
