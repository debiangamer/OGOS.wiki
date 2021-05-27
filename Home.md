Recording Gaming with OBS Studio.

Install the flathub beta version to have latest features and it works with pipewire out of box:
```
sudo apt install flatpak
flatpak remote-add --user flathub-beta https://flathub.org/beta-repo/flathub-beta.flatpakrepo
flatpak install --user flathub-beta com.obsproject.Studio

Create a desktop launcher with the command: flatpak run com.obsproject.Studio
```


