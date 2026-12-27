# Blood Vitals dashboard guide

[Quick start and CLI commands](README.md#quick-start)

## Dashboard controls

Press **?** or **F1**, or click **? Help** in the footer, to open the keyboard and mouse guide. Press Esc or click anywhere to close it. Hover over a chart, row, sortable heading or process action to highlight it and see its description in the footer. Hover hints require a terminal that reports pointer motion.

| Key | Action |
| --- | --- |
| 1 / 2 / 3 / 4 / 5 / 6 / 7 | Expand CPU, RAM, disk, network, GPU, ANE or whole-system power |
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

Vitals protects itself and PID 1. It checks the process name and kernel start time again before acting, and verifies the previous nice value for priority changes. The check and action are separate system calls. Normal Linux permissions apply.

## Reading the graphs

The first snapshot uses two samples roughly 250 ms apart. The dashboard then samples about once per second and keeps up to 300 readings in memory. Pauses leave no gap in the graphs. The next rate averages across the pause. Dots mark unfilled columns or missing GPU, system power and ANE readings. A low colored bar marks a measured zero. Each column shows the peak of the available readings when multiple samples share it.

System CPU excludes idle and I/O wait. Process CPU uses 100% per logical CPU and can exceed 100%. CPU and RAM charts use a 100% scale that expands for multithreaded processes. RAM usage is total minus available. Disk and network charts scale to the visible peak and combine both directions. Focus either chart for separate rates.

Network totals exclude loopback and can count traffic across multiple virtual interfaces. Disk totals use whole devices in /sys/block, skipping loop, RAM, zram, device mapper and md layers. Missing counters can appear as zero. Process names use printable ASCII and labels may be clipped on narrow screens.

## JSON units and fields

JSON exposes CPU in tenths of a percent, memory in KiB, and throughput in bytes per second. Process start and CPU ticks use the kernel's procfs units.

Each entry in `core_ids` identifies the Linux CPU for the corresponding entries in `cores_tenths` and `hardware.mhz`. IDs may have gaps. A newly online CPU shows zero utilization until it has two consecutive samples.

The JSON `hardware` object contains sensor values. Missing GPU usage is null. CPU clocks use MHz, die temperature uses millidegrees Celsius, and system power uses milliwatts.

## Hardware and screen size

| Environment | Support |
| --- | --- |
| Arch Linux ARM with Aurora Linux on Apple M1 | Only configuration tested so far, including GPU and ANE detection |
| Other Linux systems | Untested. Vitals requires readable procfs. Optional hardware readings depend on sysfs and driver support. |
| macOS and Windows | Unsupported |

Below 64 columns, the overview stacks the charts above the scrolling process list. The compact GPU tile shows utilization or resident GPU memory labeled **RAM**. **SYS** shows whole-system power when available.

At 80 columns the overview includes the GPU tile. At 108 columns a side panel adds per-core activity and clock speeds. Taller terminals show additional memory and throughput details. Process columns adapt to the space left after the panel.

## GPU and system power

Press **5** or run `vitals gpu` to inspect the GPU. When a driver reports utilization, the GPU chart shows that percentage. On Aurora, if utilization is unavailable, the chart labeled RAM shows the sum of resident system memory reported by visible DRM clients. A flat memory graph can accompany a busy GPU.

The expanded view lists clients by resident memory. Use `vitals gpu` for the full list. Each row shows a process holding the client, its DRM client ID, resident RAM and allocated memory. A process can have several clients. Multiple descriptors for the same client count once, including descriptors inherited across processes. Vitals shows the first holder it finds.

Vitals reads Aurora data from accessible Linux `/proc/<pid>/fdinfo` entries. Permissions and short-lived processes can limit coverage. Different clients can share buffers, so the sum can exceed unique physical memory. Missing resident counters make the aggregate unavailable. In `vitals --json`, see `hardware.gpu_clients` for raw byte counts and `hardware.gpu_busy_percent` for utilization. A null percentage means the driver supplied no reading.

Press **7** for whole-system power history or run `vitals power` for a single reading. In layouts of 64 columns or more, the overview adds the power card when the sensor is available and there are at least 112 columns with ANE or 96 without it. The reading includes the whole machine. Press **0** to return to the overview.

Vitals displays one DRM device, preferring a GPU with a `gpu_busy_percent` counter. It reads VRAM usage from `mem_info_vram_*` when available. If the NVIDIA driver lacks a utilization counter, Vitals runs `nvidia-smi` once per sample for the selected PCI device to read utilization and VRAM. Keep `nvidia-smi` on your `PATH` for these readings.

## Apple Neural Engine

Press 6 for ANE history or run `vitals ane`. At 96 columns and wider the overview adds an ANE tile when detected. The driver exposes cumulative busy nanoseconds and jobs in `/sys/class/accel/accel*/device/ane_stats`. Vitals divides the changes by elapsed time to estimate utilization and jobs per second. Zero means the counters did not advance. Missing or reset counters give unavailable rates. JSON includes the raw counters, utilization in tenths of a percent, and jobs per second in tenths under `.ane`.
