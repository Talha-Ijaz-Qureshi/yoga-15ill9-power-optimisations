# Lenovo Yoga Slim 7i 15ILL9 (Ultra 7 258V) Linux Power Optimisations

### intel-lpmd
Primarily, the best gain in power efficency is achieved by tuning the [Intel LPMD](https://github.com/intel/intel-lpmd). Out of the box the default hardware profile doesn't seem to take any effect. LPMD is what allows lunar lake [or for that matter any P/E core intel] CPUs to shine in battery life as it pins low resource tasks to the LPE cores, keep the P cores idle until only bursts/high-resource sustained tasks.

A custom hardware profile for LPMD is provided in this repo: `etc/intel_lpmd/intel_lpmd_config_F6_M189_T17.xml`. The current profile pairs well with a power management tool (i.e. TLP, PPD), and is tuned aggressively for battery life for most lightweight and/or multi-tasking, P-cores rarely kick in for such workload but turn on under very high immediate/sustained load.

Incase the current profile is too sluggish, set `<ActiveCPUs>` under `<State>  <ID>3</ID>` to `0-7` so mild-load burst tasks invoke the P-cores. You can play around with `<WLTHintNotificationDelay>` to delay how frequenly the workload changes from low load to burst. (1 means low load, 3 means burst load). A higher value will delay how quickly the workload hint changes. Recommended for balanced performance is `128` ms, lower for invoking P-cores quicker (i.e 0 or 64), higher to stay pinned to E-cores (256 or 512).

Follow the steps below to use it in LPMD:

```bash
git clone https://github.com/Talha-Ijaz-Qureshi/yoga-15ill9-power-optimisations
cd ~/yoga-15ill9-power-optimisations
sudo cp /etc/intel_lpmd/intel_lpmd_config_F6_M189.xml /etc/intel_lpmd/
sudo systemctl restart intel_lpmd.service

```
