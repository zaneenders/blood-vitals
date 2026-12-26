# Blood Vitals

A terminal process manager for Blood OS and Arch Linux, written in Blood using its `tui` runtime and `terminal` grid. It reads Linux procfs and sysfs directly.

## Run

Install the latest [Blood release](https://github.com/anomalyco/blood#get-started) and ensure `blood` and Clang are on your PATH. Run `blood run` in this folder to start the dashboard. To build a local binary and use the CLI, run the following commands.

```sh
blood build --release -o vitals
./vitals
./vitals once
./vitals ps blood-os
./vitals cpu
./vitals ram
./vitals disk
./vitals net
./vitals gpu
./vitals ane
./vitals --json
```

The default command opens the dashboard on a terminal and prints a snapshot when piped. Use `top` to explicitly request the dashboard. The minimum terminal size is 32 × 16. Below 64 columns, Vitals stacks the charts and keeps them visible while you scroll the process list with the wheel, arrow keys or `j` and `k`. Tap a metric to expand it and tap the chart to return. Run `blood check`, `blood test` and `blood lint` for development checks.

## Explore

Press **?** or **F1**, or click **? Help** in the footer, to open the keyboard and mouse guide. Press Esc or click anywhere to close it. Hover over a chart, row, sortable heading or process action to highlight it and see its description in the footer. Hover hints require a terminal that reports pointer motion.

| Key | Action |
| --- | --- |
| 1 / 2 / 3 / 4 / 5 / 6 | Expand CPU, RAM, disk, network, GPU or ANE |
| ← / → | Scroll the cores in CPU view |
| 0 | Return to the overview |
| + / − | Change the window between 30, 60 and 300 active samples |
| Space | Freeze or resume sampling |
| ↑ / ↓ or k / j | Follow a process across ranking changes |
| Home | Follow the highest-ranked row |
| Enter | Inspect the selected process and its CPU history |
| / | Filter by name or PID, then Enter to keep |
| Esc | Back out of inspection, focus or filtering |
| s | Cycle CPU, resident memory and PID sort |
| x | Request a graceful exit (SIGTERM) |
| f | Force kill (SIGKILL) |
| t / r | Suspend (SIGSTOP) or resume (SIGCONT) |
| [ / ] | Decrease or increase the nice value by one, from −20 to 19 |
| q | Quit from the dashboard |

Click a process to select it. Click the selected row to toggle inspection, where you can see the nice value and click a process action. Slow wheel movements scroll one row at a time. Fast swipes accelerate, and reversing direction, clicking or pressing a key cancels queued movement. Click PID, CPU or RSS to sort. Click a metric card to expand it and click the chart to go back. In the expanded CPU chart, the wheel scrolls through cores. Click LIVE or HOLD to toggle sampling.

The compact overview shows GPU utilization or, when available in its place, resident GPU memory labeled **RAM**. Tap **GPU** or press `5` for details. **ANE** shows the Apple Neural Engine when detected. **SYS** shows whole-system power when available.

If swiping moves the selection backwards, tap **Scroll normal** in the compact footer or press `i` to reverse it for this run. Start with `vitals top --reverse-compact-scroll` to enable it immediately. This affects wheel events below 64 columns, including CPU core browsing. Keyboard navigation and wider layouts keep their usual direction.

**Press y to confirm a process action after the prompt appears.** Any other key cancels. Force kill prevents cleanup. A lower nice value gives the selected thread higher scheduling priority and usually requires extra privileges. Linux applies nice changes to the process leader. Space only pauses dashboard sampling.

Vitals protects itself and PID 1. It checks the process name and kernel start time again before acting, and verifies the previous nice value for priority changes. The check and action are separate system calls. Normal Linux permissions apply.

## Reading the graphs

The first snapshot uses two samples roughly 250 ms apart. The dashboard then samples about once per second and keeps up to 300 readings in memory. Pauses leave no gap in the graphs. The next rate averages across the pause. Dots mark unfilled columns or missing GPU, system power and ANE readings. A low colored bar marks a measured zero. Each column shows the peak of the available readings when multiple samples share it.

System CPU excludes idle and I/O wait. Process CPU uses 100% per logical CPU and can exceed 100%. CPU and RAM charts use a 100% scale that expands for multithreaded processes. RAM usage is total minus available. Disk and network charts scale to the visible peak and combine both directions. Focus either chart for separate rates.

Network totals exclude loopback and can count traffic across multiple virtual interfaces. Disk totals use whole devices in /sys/block, skipping loop, RAM, zram, device mapper and md layers. Missing counters can appear as zero. Process names use printable ASCII and labels may be clipped on narrow screens.

JSON exposes CPU in tenths of a percent, memory in KiB, and throughput in bytes per second. Process start and CPU ticks use the kernel's procfs units.

Each entry in `core_ids` identifies the Linux CPU for the corresponding entries in `cores_tenths` and `hardware.mhz`. IDs may have gaps. A newly online CPU shows zero utilization until it has two consecutive samples.

## Hardware and screen size

| Environment | Support |
| --- | --- |
| Blood OS and Arch Linux ARM on Apple M1 | Tested locally with Aurora GPU and ANE detection |
| Other Linux systems | Requires readable procfs. Optional hardware readings depend on sysfs and driver support. |
| macOS and Windows | Unsupported |

Press 5 or run `vitals gpu` to see the detected DRM device and driver. Vitals reads GPU utilization from `gpu_busy_percent` and VRAM usage from `mem_info_vram_*` when available. It displays one GPU, preferring a device with a busy counter. On the Apple M1 with Aurora, utilization may be unavailable. In that case the GPU view can display a separately labeled whole-system power graph from the Apple SMC. Die temperature and power describe the processor package and entire machine respectively.

The JSON `hardware` object contains sensor values. Missing GPU usage is null. CPU clocks use MHz, die temperature uses millidegrees Celsius, and system power uses milliwatts.

At 80 columns the overview includes the GPU tile. At 108 columns a side panel adds per-core activity and clock speeds. Taller terminals show additional memory and throughput details. Process columns adapt to the space left after the panel.

## Apple Neural Engine

Press 6 for ANE history or run `vitals ane`. At 96 columns and wider the overview adds an ANE tile when detected. The driver exposes cumulative busy nanoseconds and jobs in `/sys/class/accel/accel*/device/ane_stats`. Vitals divides the changes by elapsed time to estimate utilization and jobs per second. Zero means the counters did not advance. Missing or reset counters give unavailable rates. JSON includes the raw counters, utilization in tenths of a percent, and jobs per second in tenths under `.ane`.
