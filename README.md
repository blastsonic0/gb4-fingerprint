# gb4-fingerprint

Non-invasive setup guide and systemd drop-in to enable the **Egis ETU905A80-E** fingerprint reader (`1c7a:05a1`) on the **Samsung Galaxy Book4 Pro (`940XGK`)** using SDCP-enabled `libfprint`.

> **Note:** Documentation and packaging prepared with AI assistance. The SDCP driver implementation itself comes from upstream work referenced below.

## Hardware

- **Machine:** Samsung Galaxy Book4 Pro (`940XGK`)
- **Sensor:** Egis ETU905A80-E (LighTuning, USB `1c7a:05a1`, Match-on-Chip)
- **Symptom with stock `libfprint`:** `fprintd-enroll` reports success, but the chip lists 0 prints and `fprintd-verify` fails immediately with `"Print was not found on the devices storage"`. The sensor requires SDCP (Secure Device Connection Protocol), which stock `egismoc` does not yet support.

## Credits

- Upstream `libfprint` MR !547 (`feature/sdcp-v2`)
- Tested build source: [`abdallah-alkanani/libfprint-egismoc-sdcp`](https://github.com/abdallah-alkanani/libfprint-egismoc-sdcp) (commit `3b0ee1f`, `1.95.2+tod1`)

## Installation (Non-Invasive)

This approach leaves the distribution `libfprint` package untouched and loads the SDCP-enabled library only for `fprintd` via a systemd drop-in.

### 1. Build `libfprint` with `egismoc` + SDCP

Clone the upstream branch (this repository does not redistribute the forked C source) and build with Meson:

```bash
git clone https://github.com/abdallah-alkanani/libfprint-egismoc-sdcp.git src
cd src
git checkout 3b0ee1f

meson setup build \
  -Ddrivers=egismoc \
  -Dtod=false \
  -Ddoc=false \
  -Dgtk-examples=false \
  -Dintrospection=false \
  -Dinstalled-tests=false
ninja -C build
```

### 2. Install the library and systemd drop-in

```bash
sudo mkdir -p /usr/local/lib/libfprint-egismoc-sdcp /etc/systemd/system/fprintd.service.d
sudo install -m 755 build/libfprint/libfprint-2.so.2.0.0 /usr/local/lib/libfprint-egismoc-sdcp/libfprint-2.so.2
cd ..
sudo install -m 644 systemd/fprintd.service.d/egismoc-sdcp.conf /etc/systemd/system/fprintd.service.d/egismoc-sdcp.conf

sudo systemctl daemon-reload
sudo systemctl restart fprintd
```

### 3. Enroll and verify

```bash
fprintd-delete "$USER"
fprintd-enroll
fprintd-verify
```

Once verification matches your enrolled finger (and rejects others), enable PAM integration:

```bash
sudo pam-auth-update --enable fprintd
```

## Windows Dual-Boot Warning

If Windows is installed on the same machine, Windows Hello will overwrite/clear the Linux fingerprint templates stored on the chip unless the fingerprint device is disabled in Windows.

## Verification

Confirm that `fprintd` loaded the local SDCP library:

```bash
sudo grep libfprint-egismoc-sdcp "/proc/$(pidof fprintd)/maps"
```

## Uninstall / Rollback

When your distribution ships a `libfprint` version with SDCP merged (MR !547), remove the drop-in and re-enroll:

```bash
sudo rm -f /etc/systemd/system/fprintd.service.d/egismoc-sdcp.conf
sudo rm -rf /usr/local/lib/libfprint-egismoc-sdcp
sudo systemctl daemon-reload
sudo systemctl restart fprintd
# Optionally disable PAM integration:
# sudo pam-auth-update --disable fprintd
```

## License

MIT (see [LICENSE](LICENSE)). External `libfprint` sources retain their own licenses (LGPL-2.1-or-later).
