# Dev book

From the source checkout:

```sh
cd ~/starch-work/starch-linux
./build.sh --build
```
./build.sh --check

./clean.sh cache

rm -rf starch-out
mkdir starch-out

Output: `starch-out/run-*/`; logs: `build/logs/`. To clear build work:
`sudo ./clean.sh work`.

- Installed packages: `manifests/minimal-packages.txt`, adjusted by `scripts/installer/profiles.py`.
- Live packages and files: `archiso/profile/`.
- Installer branding: `calamares/branding/starch/`.
- Update utility input: exactly one AppImage and one SVG in `luu-input/`.
- OS identity: live `archiso/profile/airootfs/etc/os-release`; installed `scripts/installer/configure.py`.

See [current system](docs/system-overview.md) and [development docs](docs/README.md).

I have had Astra write up an agents.md to replace the old and eventually removed machine-readme. If you don't use
AI, you can absolutely still get some value out of what's in there. 