This is just for Seth, I'm new to git.

Update code on github:

cd /home/seth/starch-linux

git status
git add -A
git commit -m "Describe what changed"
git push origin main


Update code on system:
git pull --ff-only origin main


Add code to new system:

git clone https://github.com/Starch-Linux-Project/starch-linux.git
cd starch-linux


Github auth:

sudo pacman -S github-cli
gh auth login


ISOs don't go to github, heres a copy of the tools needed:

sudo pacman -Syu --needed base-devel archiso arch-install-scripts grub \
  qemu-desktop edk2-ovmf shellcheck python python-yaml
