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
- Install the packages:
  - envycontrol
  - pamac-full & pamac-all (it's one of them, but I'm lazy to figure it out)
  - ibus-pinyin (yeah, I know a little of Chinese)
  - touchegg (for the X11 gestures extension): 
```bash
yay -S touchegg ; sudo systemctl enable --now touchegg```