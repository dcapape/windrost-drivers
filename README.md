# Drivers for windrost

The catalogue in which the Device Manager of [windrost](https://github.com/dcapape/windrost) looks for
drivers (*Update driver* → *Search automatically for drivers*). windrost downloads the whole list and looks
for your devices in it on your computer, so nobody is told which ones you have.

| Folder | Device | Maker | License | Works from windrost | Tested in windrost |
| --- | --- | --- | --- | --- | --- |
| `virtio-rng` | Random numbers of QEMU and KVM (`virtio-rng-pci`) | Red Hat | BSD-3-Clause | 0.2.0 | It gives random numbers |
| `virtio-balloon` | Memory that a virtual machine gives back (`virtio-balloon-pci`) | Red Hat | BSD-3-Clause | 0.2.0 | The memory goes down when it is asked to |
| `pvpanic` | Tells QEMU that the system has crashed (`pvpanic-pci`) | Red Hat | BSD-3-Clause | 0.2.0 | It starts |
| `virtio-serial` | Serial ports of QEMU and KVM (`virtio-serial-pci`, with `virtserialport`) | Red Hat | BSD-3-Clause | 0.2.0 | Two ports send and receive; one is unplugged while it works |
| Link in `links.txt` | Android phones with USB debugging (Google USB Driver, for `adb` and `fastboot`) | Google | [Android SDK](https://developer.android.com/studio/terms): downloaded from Google, not from here | 0.2.0 | It installs and a program opens the device, with a simulated phone. Neither `adb` nor a real phone has been tested |

windrost does not download a driver that needs a later version: the Device Manager says which one it needs. Version
0.1.0 cannot install any driver, and 0.2.0 has not been released yet.

The first four are for virtual machines. windrost does not recognize the signature of Google's, so it asks before
installing it.

Those of Red Hat come from [virtio-win](https://github.com/virtio-win/virtio-win-pkg-scripts) 0.1.302, with their
files unchanged and signed by Microsoft. The service of `virtio-balloon` that reports the memory in use
(`blnsvr.exe`) is not included: its `.inf` does not install it.

Of that same collection, these are not here: the disks and the network, because windrost already drives them; the screen,
because it does not accept such drivers; and the sockets, the input
devices and the shared folders, which have not been tested.

## Adding one

1. Make a folder in `drivers/`, with letters, numbers, `-`, `_` and `.` in its name.
2. Put in it the files of the driver as its maker gives them: the `.inf`, the `.sys`, the `.cat`…
3. Put in it its license, in a file whose name starts with `LICENSE`. **It has to allow giving the driver to others.**
   That you can download it for free does not mean that you can publish it.
4. Add it to `drivers/versions.txt` with the first version of windrost in which it works. Without it, the catalogue is
   not made.

If the license does not allow it, do not upload it: add a line to `drivers/links.txt` with the address of its maker and, at the
end, that version.

Only drivers for 64-bit Windows 10 are of use. Say in the pull request with which device you have tested it in windrost.

## How it is published

With each change in `main`, `.github/workflows/publish.yml` packs each folder, writes `index.txt` and publishes them
in a new release. windrost always reads the latest one, and checks the SHA-256 of what it downloads and
then the signature of the driver. Files must not change after having been published: a change is a new release.

The packing tool is `cargo xtask drivers`, which is in windrost. The workflow uses the commit in `WINDROST`.

Each driver has the license that is in its folder.
