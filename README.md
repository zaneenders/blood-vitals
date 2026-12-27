# Blood Vitals

Blood Vitals is a system monitor and process manager for Linux and macOS written in [Blood](https://github.com/anomalyco/blood). Watch CPU, memory, disk and network activity, then follow a process as it moves through the rankings. You can also capture a snapshot as text or JSON.

![Blood Vitals dashboard showing resource history, processes ranked by CPU usage and activity across eight cores](docs/vitals.png)

Tested on macOS 27.2.1 on Apple M5 and Arch Linux ARM with Aurora Linux on Apple M1.

## Quick start

Install [Blood](https://github.com/anomalyco/blood#get-started) and Clang. With both on your `PATH`, run the dashboard from the repository root.

```sh
blood pkg fetch
blood run
```

The dashboard needs a terminal at least 32 columns wide by 16 rows tall. Linux needs readable `/proc` data. On macOS, Vitals calls system APIs directly from Blood and runs without sudo or external monitoring tools.

GPU, Apple Neural Engine (ANE) and whole-system power readings depend on hardware and drivers. On supported Apple Silicon Macs with macOS 27, the ANE chart shows power in milliwatts. See the [dashboard guide](GUIDE.md#apple-neural-engine) for details.

## Check disk space

Run `./vitals disk` to list local mounts, or press **3** in the dashboard. Use **← / →** to switch mounts. The bar turns amber at 75% and red at 90%. Capacity comes from `df -Plk` every ten active samples and appears in the JSON `volumes` array. Read and write rates cover the whole system.

Click **Storage** or press **Tab** to see all local mounts. Select one with **↑ / ↓** and press **Enter** to scan it. From the Disk chart, **d** jumps straight to scanning the selected mount. Press **Enter** on a directory to explore it, **Esc** to cancel a scan or go back, and **Tab** to return to Monitor. Vitals keeps sampling while you browse.

Directory scans use [bdu](https://github.com/anomalyco/blood/tree/main/apps/bdu) on your `PATH` in read-only JSON mode. Each scan stays on one filesystem and shows up to 1,000 immediate children ranked by disk usage. Inaccessible files can make totals incomplete. Capacity and activity work without bdu.

## Find a busy process

1. Press `1` to see CPU history. Use `←` and `→` to browse cores, then `0` to return to the overview.
2. Use `↑` and `↓` to follow a process as the list reorders. If you know its name or PID, press `/`, type a filter and press `Enter`.
3. Press `Enter` on the selected row to inspect its CPU history and priority. Press `Esc` to go back.

**Space pauses sampling.** The processes keep running. To suspend a selected process, press `t`. To resume it, press `r`. Check the PID in the prompt and press `y` to confirm. Any other key cancels.

Press `?` for all controls or `q` to quit. The [dashboard guide](GUIDE.md) explains mouse controls, process actions and how to read the charts.

## Use the CLI

Build a local executable once, then choose a command.

```sh
blood build --release -o vitals
```

| Command | Result |
| --- | --- |
| `./vitals` | Live dashboard in a terminal, text snapshot when piped |
| `./vitals top` | Live dashboard |
| `./vitals once` | System summary and top 10 processes |
| `./vitals ps` | All processes sorted by CPU usage, then resident memory |
| `./vitals ps blood` | Processes matching `blood` |
| `./vitals cpu` | CPU breakdown. Also try `ram`, `disk`, `net`, `gpu`, `ane` or `power` |
| `./vitals --json` | Full snapshot with processes, per-core CPU usage and hardware readings |

To save a snapshot for later analysis, run `./vitals --json > snapshot.json`. See [JSON units and fields](GUIDE.md#json-units-and-fields) for how to interpret the values.

## Development

```sh
blood check
blood test
blood lint
```
