# meshputer-radio

The **M5 CardputerZero with the Cap-LoRa-1262** as a MeshCore node. A small radio daemon owns the radio and speaks
the MeshCore companion protocol on TCP port 5001, so the MeshCore phone app (or any other companion client) can
connect to it, several at a time. It runs as a systemd service and starts at boot.

One Python file. It installs [meshcore-pi](https://github.com/brianwiddas/meshcore-pi), which drives the SX1262.

## Install

On the Cardputer (Raspberry Pi OS, Debian 13 or Kali; SPI enabled; Cap-LoRa-1262 fitted):

```bash
git clone https://github.com/bramgn/meshputer-radio.git ~/git/meshputer-radio
~/git/meshputer-radio/meshputer-radio install --name YourName
meshputer-radio check                   # wiring test, sends nothing
systemctl --user start meshputer-radio  # start the radio
```

`install` is safe to repeat. It:
- installs apt packages (asks first, `-y` skips; on Kali it builds lgpio, a few minutes)
- makes a venv, installs meshcore-pi (our fork)
- writes `config.toml` with a new node key (`--key HEX` reuses one)
- links `meshputer-radio` into `~/.local/bin`
- adds a udev rule for the green ACT led (`--no-led` skips)
- sets up the systemd user service and enables it at boot (`--no-autostart` skips)

## Use

The radio is a systemd user service:

```bash
systemctl --user start meshputer-radio      # start
systemctl --user stop meshputer-radio       # stop, radio off
systemctl --user restart meshputer-radio    # after changing config.toml or the network setting
systemctl --user status meshputer-radio
systemctl --user enable meshputer-radio     # start at boot (install does this)
systemctl --user disable meshputer-radio
tail -f ~/.local/share/meshputer-radio/daemon.log
```

The rest:

```bash
meshputer-radio network up|down  # phone app over TCP, port 5001; then restart the service
meshputer-radio bluetooth up|down|pair|forget  # phone app over Bluetooth, no restart needed
meshputer-radio sound off|private|all|test
meshputer-radio check            # wiring test; stop the service first
meshputer-radio update           # git pull, re-pin meshcore-pi, restart (--check: only look)
```

**Phone app, Bluetooth:** `meshputer-radio bluetooth up`, then `meshputer-radio bluetooth pair`. In the MeshCore app scan for
the node's name (`Cardputer` by default), tap it and choose Pair: the PIN appears in the terminal, type it on the phone.
`meshputer-radio bluetooth` shows the state and the paired phones; `bluetooth forget` removes a phone on this side
(forget the Cardputer in the phone's Bluetooth settings too). The phone then is this node. One phone at a time. The scan list
shows at most 10 characters of the name, so name several Cardputers `Cardputer1`, `Cardputer2`, ... (`install --name`).
Needs the `bluetooth` group (the default user has it). If pairing fails, forget it on both sides and try again.
Forgetting on one side only works too, but the app may first fail to connect by itself and Android then asks for a PIN: type the one
`bluetooth pair` shows (a new attempt makes a new PIN, so use the latest).

**Phone app, TCP:** `meshputer-radio network up`, restart the service, then connect the MeshCore Android app over TCP/WiFi to the
Cardputer's IP (`hostname -I`), port 5001. The phone then is this node. No password: trusted networks only.

**No radio:** if the Cap-LoRa stops answering (taken off) the daemon stops after about two minutes and systemd
retries, at most 5 times in 10 minutes. Then the service stays `failed`: fix the cause, then
`systemctl --user reset-failed meshputer-radio` and start it. Switch the Cardputer off before you take the Cap-LoRa off.

## Uninstall

```bash
meshputer-radio uninstall                    # stops the radio, keeps the node identity (key, contacts, channels)
meshputer-radio uninstall --delete-identity  # removes that too: the next install is a new node
```

## Files and settings

`~/.local/share/meshputer-radio/` (override with `MESHPUTER_RADIO_HOME`): `config.toml` has the radio settings
(default EU/UK narrow: 869.618 MHz, 62.5 kHz, SF8, CR8, 14 dBm; check your local rules before raising `txpower`) and the
node's **private key**: back it up, never share it. Edit it and restart the service. Also there: meshcore-pi,
the venv, contacts, `settings.json` and the logs.

## meshcore-pi

`install` clones our fork [bramgn/meshcore-pi](https://github.com/bramgn/meshcore-pi) (branch `meshputer`) at a tested
commit. It is upstream [brianwiddas/meshcore-pi](https://github.com/brianwiddas/meshcore-pi) (`dev`) plus eight small
fixes, one commit each: multi-byte path hashes and the receive race, ACKs with extra bytes, TX power command, anonymous requests, binary
requests (repeater status, telemetry), import contact, noise floor, transmit led (`txled = ""` in `config.toml`
switches it off), and a lock between receive and transmit.

## Wiring

SX1262: **RESET GPIO26, BUSY GPIO22, DIO1 GPIO23, NSS SPI0 CE1 (`/dev/spidev0.1`)**, verified on the CardputerZero
only. The Cap's antenna switch is pin P0 of its I/O expander (I2C 0x43); the daemon switches it on (without it the
link is 10 to 15 dB weaker) and also the module's 5V supply. If the daemon is killed outright the 5V supply stays on:
`echo 0 | sudo tee /sys/class/leds/ext_5v_out/brightness`.

## License

MIT, see `LICENSE`. meshcore-pi is MIT (Copyright (c) 2025 Brian Widdas); our fixes fall under its license.
