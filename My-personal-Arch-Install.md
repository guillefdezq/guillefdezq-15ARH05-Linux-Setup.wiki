Just for the record, I: 
- use Arch Install script with both boot and root partitions loaded up so the script can auto setup it.
- use the templates/options:
  - Desktop > GNOME
  - Nvidia (Propietary)
  - PipeWire
- Quick install *yay*:
```bash
pacman -S --needed git base-devel && git clone https://aur.archlinux.org/yay.git && cd yay && makepkg -si # copied from https://github.com/Jguer/yay
```
- Enable bluetooth (damn, why it is not enabled by default?):
```bash
sudo systemctl enable --now bluetooth
```
- Disable annoying beeps on TTY:
```bash
sudo nano /etc/modprobe.d/nobeep.conf
# Inside nano:
blacklist pcspkr
blacklist snd_pcsp
```
- Install the packages:
  - envycontrol
  - pamac-full & pamac-all (it's one of them, but I'm lazy to figure it out)
  - ibus-pinyin (yeah, I know a little of Chinese)
  - ntfs-3g drivers for NTFS partitions
  - touchegg (for the X11 gestures extension)
  - timeshift (for keeping a backup in case I mess up; this is a real life saver, I'm not joking)
```bash
yay -S ibus-pinyin touchegg ; sudo systemctl enable --now touchegg```