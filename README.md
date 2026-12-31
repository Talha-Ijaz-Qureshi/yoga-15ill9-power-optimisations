# Lenovo Yoga Slim 7i 15ILL9 (Ultra 7 258V) Linux Power Optimisations

### Intel Low Power Mode Daemon `Intel-lpmd`
Primarily, the best gain in power efficency is achieved by tuning the [Intel LPMD](https://github.com/intel/intel-lpmd). Out of the box the default hardware profile is not active. LPMD is what allows lunar lake [or for that matter any P/E core intel] CPUs to shine in battery life as it pins low resource tasks to the LPE cores, keep the P cores idle until only bursts/high-resource sustained tasks.

A custom hardware profile for LPMD is provided in this repo: `etc/intel_lpmd/intel_lpmd_config_F6_M189_T17.xml`. The current profile pairs well with a power management tool (i.e. TLP, PPD), and is tuned aggressively for battery life for most lightweight and/or multi-tasking, P-cores rarely kick in for such workload but turn on under very high immediate/sustained load.

Incase the current profile is too sluggish, set `<ActiveCPUs>` under `<State>  <ID>3</ID>` to `0-7` so mild-load burst tasks invoke the P-cores. You can play around with `<WLTHintNotificationDelay>` to delay how frequenly the workload changes from low load to burst. (1 means low load, 3 means burst load). A higher value will delay how quickly the workload hint changes. Recommended for balanced performance is `128` ms, lower for invoking P-cores quicker (i.e 0 or 64), higher to stay pinned to E-cores (256 or 512).

Follow the steps below to use it in LPMD:

```bash
git clone https://github.com/Talha-Ijaz-Qureshi/yoga-15ill9-power-optimisations
cd ~/yoga-15ill9-power-optimisations
sudo cp /etc/intel_lpmd/intel_lpmd_config_F6_M189_T17.xml /etc/intel_lpmd/
sudo systemctl restart intel_lpmd.service
```

### Intel's EAS scheduler

In my testing, intel's [EAS](https://www.phoronix.com/news/Intel-P-State-EAS-Experimental) scheduler did not perform as as well as my custom intel-lpmd profile, your results may vary and is a good experiment to try.

Keep in mind both EAS and lpmd conflict each other in function though they operate at different levels (EAS in kernel, lpmd in userpsace), choose only one at a time. Your power management tool (i.e. TLP, ppd) will also conflict with EAS in terms of intel_pstate and scaling governer, but EPP is free to configure as per your liking.

To use EAS scheduler, disable and stop the `intel_lpmd.service` if not done already. In your power management tool (i.e TLP), configure:
- `intel_pstate` to `passive`
- And scaling governer to `schedutil`

Enable it:

```bash
sudo sysctl -w kernel.sched_energy_aware=1
```

### NPU offload for IR facial-recognition

In Linux, the NPU cannot be leveraged the way its typically used in Windows, or at least as easily and readily, even then its a glorified deadspace on the SoC. But possibly the only worthwhile and actually great use is offloading IR facial recognition to the NPU, it saves quite a bit of CPU spikes and works significantly quicker (and insanely efficient, while scanning it only consumes about 0.15-0.2w and lasts for a split second). Howdy does not support NPU, and gaze is significantly faster, has a bunch of featuers and _isn't a dead project_. Most newer kernels should have the NPU driver already loaded, so most of the work required to set it up is installing OpenVINO. To get it working in Gaze:

Install `onnxruntime_openvino-*-manylinux_2_28_x86_64.whl` from [https://pypi.org/project/onnxruntime-openvino/#files](https://pypi.org/project/onnxruntime-openvino/#files).

Extract the `.whl` file. 

Then copy the files under `onnxruntime/capi/` to `/opt/onnxruntime-openvino` (best to keep 3rd party libraries not managed by your package manager under `/opt/`). Since gaze runs as root, the file needs to be owned by root as well.

```bash
sudo mkdir /opt/onnxruntime-openvino/
sudo cp -a onnxruntime/capi/. /opt/onnxruntime-openvino/
sudo chown -R root:root /opt/onnxruntime-openvino
```

Gaze only looks for `libonnxruntime.so`, and our downloaded file contains a version in its name, create a symbolic link to point to an unversioned name.

```bash
sudo ln -sf /opt/onnxruntime-openvino/libonnxruntime.so.* /opt/onnxruntime-openvino/libonnxruntime.so
```

Configure the runtime in gaze. Symlink the symlink into gaze's runtime folder. And point to the library path

```bash
sudo mkdir /usr/lib/gaze/runtimes/openvino
sudo ln -sf /opt/onnxruntime-openvino/libonnxruntime.so /usr/lib/gaze/runtimes/openvino/libonnxruntime.so
cat <<'EOF' | sudo tee /usr/lib/gaze/runtimes/openvino/library-path
/opt/onnxruntime-openvino:/usr/lib
EOF
```

Configure gaze as normal, select NPU under inference execution provider under the UI or edit the `/etc/gaze/config.toml` file and restart the `gazed` service.

### RCU kernel parameters

Adding `rcu_nocbs=all` and `rcutree.enable_rcu_lazy=1` to your kernel parameters is another way of improving your power consumption, although not significantly. These parameters work to minimise CPU wake-ups. A CPU's idle governer (default governer is `menu`) tries to stay in the deepest c-state depending on the task, so naturally the more lower you can bring your CPU calls, the longer the CPU keeps its deep c-state residency. You can read up more about it [here.](https://discourse.ubuntu.com/t/fine-tuning-the-ubuntu-24-04-kernel-for-low-latency-throughput-and-power-efficiency/44834)

Follow your distro's guide on how to add kernel boot parameters.
