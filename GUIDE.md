# GPU and system power

Press **5** or run `vitals gpu` to inspect the GPU. When a driver reports utilization, the GPU chart shows that percentage. On Aurora, if utilization is unavailable, the chart labeled RAM shows the sum of resident system memory reported by visible DRM clients. A flat memory graph can accompany a busy GPU.

The expanded view lists clients by resident memory. Use `vitals gpu` for the full list. Each row shows a process holding the client, its DRM client ID, resident RAM and allocated memory. A process can have several clients. Multiple descriptors for the same client count once, including descriptors inherited across processes. Vitals shows the first holder it finds.

Vitals reads Aurora data from accessible Linux `/proc/<pid>/fdinfo` entries. Permissions and short-lived processes can limit coverage. Different clients can share buffers, so the sum can exceed unique physical memory. Missing resident counters make the aggregate unavailable. In `vitals --json`, see `hardware.gpu_clients` for raw byte counts and `hardware.gpu_busy_percent` for utilization. A null percentage means the driver supplied no reading.

Press **7** for whole-system power history or run `vitals power` for a single reading. The overview adds the power card when the sensor is available and there are at least 112 columns with ANE or 96 without it. The reading includes the whole machine. Press **0** to return to the overview.
