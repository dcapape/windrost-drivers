# Drivers for windrost

The catalogue in which the Device Manager of [windrost](https://github.com/dcapape/windrost) looks for
drivers (*Update driver* → *Search automatically for drivers*). windrost downloads the whole list and looks
for your devices in it on your computer, so nobody is told which ones you have.

There are no drivers in it yet.

## Adding one

1. Make a folder in `drivers/`, with letters, numbers, `-`, `_` and `.` in its name.
2. Put in it the files of the driver as its maker gives them: the `.inf`, the `.sys`, the `.cat`…
3. Put in it its license, in a file whose name starts with `LICENSE`. **It has to allow giving the driver to others.**
   That you can download it for free does not mean that you can publish it.

If the license does not allow it, do not upload it: add a line to `drivers/links.txt` with the address of its maker.

Only drivers for 64-bit Windows 10 are of use. Say in the pull request with which device you have tested it in windrost.

## How it is published

With each change in `main`, `.github/workflows/publish.yml` packs each folder, writes `index.txt` and publishes them
in a new release. windrost always reads the latest one, and checks the SHA-256 of what it downloads and
then the signature of the driver. Files must not change after having been published: a change is a new release.

The packing tool is `cargo xtask drivers`, which is in windrost. The workflow uses the commit in `WINDROST`.

Each driver has the license that is in its folder.
