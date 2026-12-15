# Changelog

## 1.0.0
- First public release.
- Position from a USB u-blox receiver is sent to the factory navigation.
- Receiver set up on every start (RAM only): automotive dynamic model, SBAS/EGNOS, `PUBX,00` accuracy messages.
- Sending starts only after a good 3D fix (≥ 5 satellites, accuracy < 20 m).
- Last real heading is kept when standing still or driving very slowly.
- Real accuracy (hAcc/vAcc) and GPS time are passed to the navigation.
- Works behind a USB hub.
