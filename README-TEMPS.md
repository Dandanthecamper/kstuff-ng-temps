# kstuff-ng + temps

Fork of [EchoStretch/kstuff-ng](https://github.com/EchoStretch/kstuff-ng) (GPL-3.0) with one extra userland thread
(`src/temps/temps_monitor.c`) that:

- serves a live CPU/SoC temperature page on `http://PS5-IP:9123`
- shows a PS5 toast when CPU or SoC reaches the alert limit (default 85 C; `/data/kstuff-temps.cfg` with `alert=80`, `alert=0` disables)

The workflow patches `src/main.c` at build time, so upstream updates merge cleanly. Not an official build.
