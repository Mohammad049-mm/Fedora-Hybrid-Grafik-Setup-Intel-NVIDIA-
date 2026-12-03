# Fedora-Hybrid-Grafik-Setup-Intel-NVIDIA-
Dieses Setup sorgt dafür, dass der GNOME-Desktop (`gnome-shell`), Browser und Alltags-Apps dauerhaft auf der sparsamen **Intel-Grafikkarte** laufen, während die **NVIDIA-GPU** im Leerlauf (`P8`) ruht und nur bei Spielen oder 3D-Apps aktiv wird.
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
printf 'SUBSYSTEM=="drm", ENV{DEVTYPE}=="drm_minor", KERNELS=="0000:00:02.0", TAG+="mutter-device-preferred-primary"
SUBSYSTEM=="drm", ENV{DEVTYPE}=="drm_minor", KERNELS=="0000:01:00.0", TAG+="mutter-device-ignore"
' | sudo tee /etc/udev/rules.d/99-mutter-primary-gpu.rules
sudo dracut --force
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

**C) Prüfen, ob die NVIDIA-Karte im Leerlauf ruht:**
```bash
nvidia-smi
```
*(Erwartung: Firefox & Terminal tauchen nicht mehr auf, `gnome-shell` belegt maximal `1–4 MiB`, Zustand ist `P8` bei minimaler Wattzahl).*

---

## 4. Optional: Runtime D3 (Tiefschlaf der NVIDIA-GPU) testen
Prüfen, ob das Mainboard/BIOS den kompletten Schlafmodus (0 Watt) unterstützt:
```bash
cat /proc/driver/nvidia/gpus/*/power
```
* **Aktivieren (falls unterstützt):**
  ```bash
  echo 'options nvidia "NVreg_DynamicPowerManagement=0x02"' | sudo tee /etc/modprobe.d/nvidia-power.conf && sudo dracut --force && reboot
  ```
* **Rückgängig machen (falls `Not supported` angezeigt wird):**
  ```bash
  sudo rm -f /etc/modprobe.d/nvidia-power.conf && sudo dracut --force && reboot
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
* **NVIDIA GPU Verbrauch:**
  ```bash
  nvidia-smi --query-gpu=power.draw --format=csv,noheader
  ```
* **Gesamter Laptop (im Akkubetrieb ohne Netzteil):**
  ```bash
awk -F= '/STATUS/{s=$2} /POWER_NOW/{p=$2} END {printf "%s: %.2f W\n", s, p/1000000}' /sys/class/power_supply/BAT*/uevent

  ```
  *(Hinweis: Bei Lenovo-Laptops mit aktivem 80-%-Ladelimit/Conservation Mode zeigt der Sensor bis ca. 75 % Akkustand oft `0.00 W` an).*
