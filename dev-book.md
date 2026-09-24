Dev book:


Build command:

cd /home/seth/starch-linux

sudo ./clean.sh work
sudo ./clean.sh work
./build.sh --build

cd ~/starch-work/starch-linux
sudo ./clean.sh work
./build.sh --build



Clear output directory:

rm -rf starch-out
mkdir starch-out


Preflight checks:

./build.sh --check


The package list for Calamares is in manifests/minimal-packages.txt

luu-input is for packaging luu for release, folder needs to have app image and icon

starch-branding is self explanatory /calamares/branding