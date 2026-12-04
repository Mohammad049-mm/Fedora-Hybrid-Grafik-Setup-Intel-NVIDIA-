# Fedora Hybrid-Grafik-Setup (Intel + NVIDIA)
Dieses Setup sorgt dafür, dass der GNOME-Desktop (`gnome-shell`), Browser und Alltags-Apps dauerhaft auf der sparsamen **Intel-Grafikkarte** laufen, während die **NVIDIA-GPU** im Leerlauf komplett in den Tiefschlaf (`suspended` / `0 W`) wechselt und nur bei Spielen oder 3D-Apps aktiv wird.

## 1. Hardware & Anschlüsse prüfen
Prüfen, welche GPUs erkannt werden und über welche Karte das interne Display (`eDP`) läuft:
```bash
lspci -k | grep -A 2 -E "(VGA|3D)"
grep . /sys/class/drm/card*-*/status
```
* **Ziel:** `eDP-1` sollte an der Intel-Karte hängen (`connected`). Falls es an NVIDIA hängt, im BIOS unter *Graphic Device* auf **Switchable / Dynamic Graphics** umstellen.

---

## 2. Updatesichere udev-Regel für GNOME (Mutter) einrichten
Weist GNOME dauerhaft die Intel-GPU (`0000:00:02.0`) als primäre Grafikkarte zu – unabhängig davon, ob sie als `card0` oder `card1` erkannt wird:
```bash
printf 'SUBSYSTEM=="drm", ENV{DEVTYPE}=="drm_minor", KERNELS=="0000:00:02.0", TAG+="mutter-device-preferred-primary"\n' | sudo tee /etc/udev/rules.d/99-mutter-primary-gpu.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```
*(Falls die Intel-GPU auf einem anderen System eine andere PCI-ID hat, diese vorher mit `lspci` prüfen).*

**Danach einmal komplett neu starten:**
```bash
reboot
```

---

## 3. Erfolg nach dem Neustart prüfen

**A) Prüfen, ob GNOME das Tag auf der Intel-Karte erkannt hat:**
```bash
udevadm info -q property -n /dev/dri/card1 | grep mutter
```
*(Erwartete Ausgabe: `mutter-device-preferred-primary`)*

**B) Prüfen, ob der Desktop auf Intel rendert:**
```bash
glxinfo | grep "OpenGL renderer"
```
*(Erwartete Ausgabe: `Mesa Intel(R) Graphics ...`)*

**C) Prüfen, ob die NVIDIA-Karte schläft (ohne sie durch `nvidia-smi` aufzuwecken):**
```bash
cat /sys/bus/pci/devices/0000:01:00.0/power/runtime_status
```
*(Erwartete Ausgabe im Leerlauf: `suspended`)*

---

## 4. Runtime D3 (Tiefschlaf der NVIDIA-GPU mit 0 Watt) aktivieren
Aktiviert feingranulares Runtime D3 und verhindert durch `omit_drivers`, dass der NVIDIA-Treiber im frühen `initramfs` vor dem Lenovo-BIOS lädt (löst den Cold-Boot-Bug):

* **Aktivieren:**
  ```bash
  echo 'options nvidia NVreg_DynamicPowerManagement=0x02' | sudo tee /etc/modprobe.d/nvidia-pm.conf
  echo 'omit_drivers+=" nvidia nvidia-drm nvidia-modeset nvidia-uvm "' | sudo tee /etc/dracut.conf.d/nvidia-omit.conf
  sudo systemctl enable --now nvidia-persistenced.service nvidia-powerd.service
  sudo dracut --force && poweroff
  ```
* **Status prüfen (nach dem Einschalten):**
  ```bash
  cat /proc/driver/nvidia/gpus/*/power | head -n 4
  ```
  *(Erwartung: `Runtime D3 status: Enabled (fine-grained)` und `Video Memory: Off`)*
* **Rückgängig machen (falls nötig):**
  ```bash
  sudo rm -f /etc/modprobe.d/nvidia-pm.conf /etc/dracut.conf.d/nvidia-omit.conf
  sudo dracut --force && reboot
  ```

---

## 5. Firmware / BIOS unter Fedora aktualisieren
```bash
sudo fwupdmgr refresh --force
sudo fwupdmgr get-updates
sudo fwupdmgr update
```
*(Netzteil vor dem Update anschließen).*

---

## 6. Akku- & Stromverbrauch prüfen
* **GPU-Schlafzustand (ohne Aufwecken):**
  ```bash
  cat /sys/bus/pci/devices/0000:01:00.0/power/runtime_status
  ```
  *(Bei `suspended` verbraucht die NVIDIA-GPU `0 W`.)*
* **Gesamter Laptop (im Akkubetrieb ohne Netzteil):**
  ```bash
  awk -F= '/STATUS/{s=\$2} /POWER_NOW/{p=\$2} END {printf "%s: %.2f W\n", s, p/1000000}' /sys/class/power_supply/BAT*/uevent
  ```
  *(Hinweis: Bei Lenovo-Laptops mit aktivem 80-%-Ladelimit/Conservation Mode zeigt der Sensor am Netzteil bis ca. 75 % Akkustand oft `0.00 W` an).*
