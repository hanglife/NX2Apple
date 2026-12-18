# Windows to iPhone transfer measurements

The measurements cover USB and paired Wi-Fi transfers to an app's shared Documents folder. The launcher's code is unchanged. Only synthetic files were sent. No games, phone identifiers, pairing records or local paths are included.

- [Read the report in Chinese](report.zh-CN.md)
- [Download the standalone interactive report](report.zh-CN.html) using **Download raw file**, then open it locally.
- [View the measured throughput curves](write-speed.svg)
- [Per-run metrics](runs.csv) and [time series](seconds.csv)

Each pair used the same file. Pairs 1–3 used 1 GiB each, pair 4 used 4,303,356,031 bytes. The final partial second counts toward total throughput. Only full one-second windows contribute to the rate chart and percentiles. The phone remained plugged in throughout. The wireless route opened a separate paired TCP connection. These are observations from a single setup, not a prediction of sustained performance on other hardware.
