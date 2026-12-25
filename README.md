# Lenovo Yoga Slim 7i 15ILL9 (Ultra 7 258V) Linux Power Optimisations

### intel-lpmd
Primarily, the best gain in power efficency is achieved by tuning the [Intel LPMD](https://github.com/intel/intel-lpmd). Out of the box the default hardware profile doesn't seem to take any effect. LPMD is what allows lunar lake [or for that matter any P/E core intel] CPUs to shine in battery life as it pins low resource tasks to the LPE cores, keep the P cores idle until only bursts/high-resource sustained tasks.

A custom hardware profile for LPMD is provided in this repo: `etc/intel_lpmd/intel_lpmd_config_F6_M189_T17.xml`. Follow the steps below to use it in LPMD

```bash
git clone https://github.com/Talha-Ijaz-Qureshi/yoga-15ill9-power-optimisations
cd ~/yoga-15ill9-power-optimisations
sudo cp /etc/intel_lpmd/intel_lpmd_config_F6_M189.xml /etc/intel_lpmd/
sudo systemctl restart intel_lpmd.service

```
### Block intel ISH module

Alternatively I cannot find anyway to use the ambient and ToF sensors on this device, but intel ISH module is loaded in regardless, not sure just how effective suspending is for battery life but D0 to D3hot on the hardware as reported by the kernel is probably still worthwhile. The systemd service is located in the repo: `etc/systemd/system/unbind-ish.service`.

```bash
sudo cp etc/systemd/system/unbind-ish.service /etc/systemd/system/unbind-ish.service
sudo systemctl daemon-reload
sudo systemctl enable --now unbind-ish.service
```
