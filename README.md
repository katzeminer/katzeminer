<p align="center">
  <a href="https://katzeminer.com"><img src="https://katzeminer.com/img/github/banner.gif" alt="KatzeMiner: three miner cats at a mining rig" width="100%"></a>
</p>

<p align="center"><b>Mines Pearl on your graphics card. Easy to start.</b><br>
One flag tunes your card. It can share the GPU with your AI apps. The fee is 1&nbsp;%.</p>

<p align="center">
  <a href="https://github.com/katzeminer/katzeminer/releases/latest"><img src="https://img.shields.io/github/v/release/katzeminer/katzeminer?include_prereleases&style=flat-square&label=release&labelColor=08102B&color=FCBB23" alt="Latest release"></a>
  <a href="https://github.com/katzeminer/katzeminer/releases"><img src="https://img.shields.io/github/downloads/katzeminer/katzeminer/total?style=flat-square&labelColor=08102B&color=EF761F" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Linux%20·%20Windows%20·%20HiveOS%20·%20mmpOS-F7E7CF?style=flat-square&labelColor=08102B" alt="Platforms: Linux, Windows, HiveOS, mmpOS">
</p>

<h2 align="center"><img src="https://katzeminer.com/img/github/hashrate.gif" alt="Katze runs in a hamster wheel wired to a graphics card" width="120"><br>Hashrate</h2>

<p align="center">Pearl · TH/s</p>

<div align="center">

<!--hashrate:start-->
<table>
<tr><th colspan="7" align="left">RTX 5090 · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>513</b></td><td align="right">473 W</td><td align="right">+375 curve @​2940</td><td align="right">405</td><td align="right">−25 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5090.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>479</b></td><td align="right">400 W</td><td align="right">+360 curve @​2895</td><td align="right">405</td><td align="right">−60 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5090.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>446</b></td><td align="right">344 W</td><td align="right">+480 curve @​2565</td><td align="right">405</td><td align="right">−65 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5090.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 5090</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5090.power.record">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5090.balanced.record">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5090.eco.extreme">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>513</b></td><td align="center"><b>479</b></td><td align="center"><b>446</b></td></tr><tr><td>Board power</td><td align="center">473 W</td><td align="center">400 W</td><td align="center">344 W</td></tr><tr><td>Efficiency</td><td align="center">1.08 TH/W</td><td align="center">1.20 TH/W</td><td align="center">1.30 TH/W</td></tr><tr><td>Source</td><td align="center">Record run</td><td align="center">Record run</td><td align="center"><code>eco:extreme</code></td></tr><tr><td>Power limit</td><td align="center">550 W</td><td align="center">400 W</td><td align="center">400 W</td></tr><tr><td>Core lock</td><td align="center">2940 MHz</td><td align="center">2895 MHz</td><td align="center">2565 MHz</td></tr><tr><td>V/F curve</td><td align="center">45–82 +375</td><td align="center">45–76 +360</td><td align="center">15–72 +480<br>73–126 −500</td></tr><tr><td>Memory</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td></tr><tr><td>Core voltage</td><td align="center">−25 mV</td><td align="center">−60 mV</td><td align="center">−65 mV</td></tr></table>

<b>Power</b>

```
--pl 550 --lock-core 2940 --vf-points 45-82:+375 --lock-mem 405 --vddc-offset=-25 --xbar-offset 400 --vddc-loaded on --gpu-kernel perf-13
```

<b>Balanced</b>

```
--pl 400 --lock-core 2895 --vf-points 45-76:+360 --lock-mem 405 --vddc-offset=-60 --xbar-offset 400 --gpu-kernel perf-13
```

<b>Eco</b>

```
--oc-profile eco:extreme
```

```
--pl 400 --lock-core 2565 --vf-points 15-72:+480/73-126:-500 --lock-mem 405 --vddc-offset=-65 --gpu-kernel perf-13
```

</details>

<table>
<tr><th colspan="7" align="left">RTX 5080 · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>282</b></td><td align="right">337 W</td><td align="right">+540 curve @​≤3270</td><td align="right">7001</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5080.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>253</b></td><td align="right">218 W</td><td align="right">+510 curve @​≤2925</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5080.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>229</b></td><td align="right">174 W</td><td align="right">+435 curve @​2640</td><td align="right">405</td><td align="right">−30 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5080.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 5080</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5080.power.record">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5080.balanced.extreme">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5080.eco.extreme">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>282</b></td><td align="center"><b>253</b></td><td align="center"><b>229</b></td></tr><tr><td>Board power</td><td align="center">337 W</td><td align="center">218 W</td><td align="center">174 W</td></tr><tr><td>Efficiency</td><td align="center">0.84 TH/W</td><td align="center">1.16 TH/W</td><td align="center">1.32 TH/W</td></tr><tr><td>Source</td><td align="center">Record run</td><td align="center"><code>balanced:extreme</code></td><td align="center"><code>eco:extreme</code></td></tr><tr><td>Power limit</td><td align="center">350 W</td><td align="center">250 W</td><td align="center">250 W</td></tr><tr><td>Core lock</td><td align="center">180–3270 MHz<br>boost ceiling</td><td align="center">180–2925 MHz<br>boost ceiling</td><td align="center">2640 MHz</td></tr><tr><td>V/F curve</td><td align="center">45–90 +540<br>91–95 +470<br>96–100 +385<br>101–126 −500</td><td align="center">20–72 +510<br>73–78 +460<br>79–126 −700</td><td align="center">20–72 +435<br>73–126 −700</td></tr><tr><td>Memory</td><td align="center">lock 7001 MHz</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td></tr><tr><td>Core voltage</td><td align="center">—</td><td align="center">—</td><td align="center">−30 mV</td></tr></table>

<b>Power</b>

```
--pl 350 --lock-core 180:3270 --lock-core-mode 1 --vf-points 45-90:+540/91-95:+470/96-100:+385/101-126:-500 --lock-mem 7001 --gpu-kernel perf-13
```

<b>Balanced</b>

```
--oc-profile balanced:extreme
```

```
--pl 250 --lock-core 180:2925 --lock-core-mode 1 --vf-points 20-72:+510/73-78:+460/79-126:-700 --lock-mem 405 --gpu-kernel perf-13
```

<b>Eco</b>

```
--oc-profile eco:extreme
```

```
--pl 250 --lock-core 2640 --vf-points 20-72:+435/73-126:-700 --lock-mem 405 --vddc-offset=-30 --gpu-kernel perf-13
```

</details>

<table>
<tr><th colspan="7" align="left">RTX 5070 Ti · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>235</b></td><td align="right">300 W</td><td align="right">+470 curve @​≤3270</td><td align="right">7001</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5070-ti.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>218</b></td><td align="right">216 W</td><td align="right">+560 curve @​≤3015</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5070-ti.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>194</b></td><td align="right">157 W</td><td align="right">+485 curve @​2700</td><td align="right">405</td><td align="right">−40 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5070-ti.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 5070 Ti</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5070-ti.power.pro">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5070-ti.balanced.extreme">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5070-ti.eco.extreme">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>235</b></td><td align="center"><b>218</b></td><td align="center"><b>194</b></td></tr><tr><td>Board power</td><td align="center">300 W</td><td align="center">216 W</td><td align="center">157 W</td></tr><tr><td>Efficiency</td><td align="center">0.78 TH/W</td><td align="center">1.01 TH/W</td><td align="center">1.24 TH/W</td></tr><tr><td>Source</td><td align="center"><code>power:pro</code></td><td align="center"><code>balanced:extreme</code></td><td align="center"><code>eco:extreme</code></td></tr><tr><td>Power limit</td><td align="center">300 W</td><td align="center">250 W</td><td align="center">250 W</td></tr><tr><td>Core lock</td><td align="center">210–3270 MHz<br>boost ceiling</td><td align="center">210–3015 MHz<br>boost ceiling</td><td align="center">2700 MHz</td></tr><tr><td>V/F curve</td><td align="center">20–94 +470<br>95–99 +380<br>100–126 −500</td><td align="center">20–78 +560<br>79–126 −500</td><td align="center">20–67 +485<br>68–126 −500</td></tr><tr><td>Memory</td><td align="center">lock 7001 MHz</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td></tr><tr><td>Core voltage</td><td align="center">—</td><td align="center">—</td><td align="center">−40 mV</td></tr></table>

<b>Power</b>

```
--oc-profile power:pro
```

```
--pl 300 --lock-core 210:3270 --lock-core-mode 1 --vf-points 20-94:+470/95-99:+380/100-126:-500 --lock-mem 7001 --gpu-kernel perf-13
```

<b>Balanced</b>

```
--oc-profile balanced:extreme
```

```
--pl 250 --lock-core 210:3015 --lock-core-mode 1 --vf-points 20-78:+560/79-126:-500 --lock-mem 405 --gpu-kernel perf-13
```

<b>Eco</b>

```
--oc-profile eco:extreme
```

```
--pl 250 --lock-core 2700 --vf-points 20-67:+485/68-126:-500 --lock-mem 405 --vddc-offset=-40 --gpu-kernel perf-13
```

</details>

<table>
<tr><th colspan="7" align="left">RTX 5070 · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>164</b></td><td align="right">237 W</td><td align="right">+525 curve @​≤3330</td><td align="right">7001</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5070.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>151</b></td><td align="right">162 W</td><td align="right">+525 curve @​≤3060</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5070.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>140</b></td><td align="right">114 W</td><td align="right">+475 curve @​2800</td><td align="right">405</td><td align="right">−45 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5070.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 5070</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5070.power.record">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5070.balanced.extreme">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5070.eco.pro">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>164</b></td><td align="center"><b>151</b></td><td align="center"><b>140</b></td></tr><tr><td>Board power</td><td align="center">237 W</td><td align="center">162 W</td><td align="center">114 W</td></tr><tr><td>Efficiency</td><td align="center">0.69 TH/W</td><td align="center">0.93 TH/W</td><td align="center">1.23 TH/W</td></tr><tr><td>Source</td><td align="center">Record run</td><td align="center"><code>balanced:extreme</code></td><td align="center"><code>eco:pro</code></td></tr><tr><td>Power limit</td><td align="center">250 W</td><td align="center">215 W</td><td align="center">175 W</td></tr><tr><td>Core lock</td><td align="center">210–3330 MHz<br>boost ceiling</td><td align="center">210–3060 MHz<br>boost ceiling</td><td align="center">2800 MHz</td></tr><tr><td>V/F curve</td><td align="center">20–94 +525<br>95–100 +485<br>101–126 −500</td><td align="center">20–84 +525<br>85–126 −500</td><td align="center">20–82 +475<br>83–126 −500</td></tr><tr><td>Memory</td><td align="center">lock 7001 MHz</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td></tr><tr><td>Core voltage</td><td align="center">—</td><td align="center">—</td><td align="center">−45 mV</td></tr></table>

<b>Power</b>

```
--pl 250 --lock-core 210:3330 --lock-core-mode 1 --vf-points 20-94:+525/95-100:+485/101-126:-500 --lock-mem 7001 --gpu-kernel perf-13
```

<b>Balanced</b>

```
--oc-profile balanced:extreme
```

```
--pl 215 --lock-core 210:3060 --lock-core-mode 1 --vf-points 20-84:+525/85-126:-500 --lock-mem 405 --gpu-kernel perf-13
```

<b>Eco</b>

```
--oc-profile eco:pro
```

```
--pl 175 --lock-core 2800 --vf-points 20-82:+475/83-126:-500 --lock-mem 405 --vddc-offset=-45 --gpu-kernel perf-13
```

</details>

<table>
<tr><th colspan="7" align="left">RTX 5060 Ti · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>124</b></td><td align="right">178 W</td><td align="right">+550 curve</td><td align="right">7001</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5060-ti.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>120</b></td><td align="right">137 W</td><td align="right">+600 curve @​≤3195</td><td align="right">7001</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5060-ti.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>109</b></td><td align="right">101 W</td><td align="right">+635 curve @​≤2940</td><td align="right">810</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5060-ti.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 5060 Ti</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5060-ti.power.extreme">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5060-ti.balanced.extreme">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5060-ti.eco.record">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>124</b></td><td align="center"><b>120</b></td><td align="center"><b>109</b></td></tr><tr><td>Board power</td><td align="center">178 W</td><td align="center">137 W</td><td align="center">101 W</td></tr><tr><td>Efficiency</td><td align="center">0.70 TH/W</td><td align="center">0.88 TH/W</td><td align="center">1.08 TH/W</td></tr><tr><td>Source</td><td align="center"><code>power:extreme</code></td><td align="center"><code>balanced:extreme</code></td><td align="center">Record run</td></tr><tr><td>Power limit</td><td align="center">180 W</td><td align="center">150 W</td><td align="center">180 W</td></tr><tr><td>Core lock</td><td align="center">—</td><td align="center">210–3195 MHz<br>boost ceiling</td><td align="center">210–2940 MHz<br>boost ceiling</td></tr><tr><td>V/F curve</td><td align="center">20–99 +550<br>100–126 −500</td><td align="center">20–92 +600<br>93–126 −500</td><td align="center">20–84 +635<br>85–126 −600</td></tr><tr><td>Memory</td><td align="center">lock 7001 MHz</td><td align="center">lock 7001 MHz</td><td align="center">lock 810 MHz</td></tr><tr><td>Core voltage</td><td align="center">—</td><td align="center">—</td><td align="center">—</td></tr></table>

<b>Power</b>

```
--oc-profile power:extreme
```

```
--pl 180 --vf-points 20-99:+550/100-126:-500 --lock-mem 7001 --gpu-kernel perf-13
```

<b>Balanced</b>

```
--oc-profile balanced:extreme
```

```
--pl 150 --lock-core 210:3195 --lock-core-mode 1 --vf-points 20-92:+600/93-126:-500 --lock-mem 7001 --gpu-kernel perf-13
```

<b>Eco</b>

```
--pl 180 --lock-core 210:2940 --lock-core-mode 1 --vf-points 20-84:+635/85-126:-600 --lock-mem 810 --gpu-kernel perf-13
```

</details>

<table>
<tr><th colspan="7" align="left">RTX PRO 6000 · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>573</b></td><td align="right">549 W</td><td align="right">+515 curve @​≤2970</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-pro-6000.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>513</b></td><td align="right">420 W</td><td align="right">+500 curve @​≤3075</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-pro-6000.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>412</b></td><td align="right">300 W</td><td align="right">+720 curve @​≤2250</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-pro-6000.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX PRO 6000</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-pro-6000.power.record">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-pro-6000.balanced.extreme">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-pro-6000.eco.record">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>573</b></td><td align="center"><b>513</b></td><td align="center"><b>412</b></td></tr><tr><td>Board power</td><td align="center">549 W</td><td align="center">420 W</td><td align="center">300 W</td></tr><tr><td>Efficiency</td><td align="center">1.04 TH/W</td><td align="center">1.22 TH/W</td><td align="center">1.37 TH/W</td></tr><tr><td>Source</td><td align="center">Record run</td><td align="center"><code>balanced:extreme</code></td><td align="center">Record run</td></tr><tr><td>Power limit</td><td align="center">550 W</td><td align="center">420 W</td><td align="center">300 W</td></tr><tr><td>Core lock</td><td align="center">180–2970 MHz<br>boost ceiling</td><td align="center">180–3075 MHz<br>boost ceiling</td><td align="center">180–2250 MHz<br>boost ceiling</td></tr><tr><td>V/F curve</td><td align="center">10–77 +515<br>78–126 −700</td><td align="center">10–95 +500<br>96–126 −400</td><td align="center">10–72 +720<br>73–80 +350<br>81–126 −600</td></tr><tr><td>Memory</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td></tr><tr><td>Core voltage</td><td align="center">—</td><td align="center">—</td><td align="center">—</td></tr></table>

<b>Power</b>

```
--pl 550 --lock-core 180:2970 --lock-core-mode 1 --vf-points 10-77:+515/78-126:-700 --lock-mem 405 --gpu-kernel perf-12
```

<b>Balanced</b>

```
--oc-profile balanced:extreme
```

```
--pl 420 --lock-core 180:3075 --lock-core-mode 1 --vf-points 10-95:+500/96-126:-400 --lock-mem 405 --gpu-kernel perf-13
```

<b>Eco</b>

```
--pl 300 --lock-core 180:2250 --lock-core-mode 1 --vf-points 10-72:+720/73-80:+350/81-126:-600 --lock-mem 405 --gpu-kernel perf-13
```

</details>

<table>
<tr><th colspan="7" align="left">RTX 4090 · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>387</b></td><td align="right">449 W</td><td align="right">+225 curve @​≤2940</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-4090.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>365</b></td><td align="right">350 W</td><td align="right">+305 curve @​≤2790</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-4090.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>346</b></td><td align="right">300 W</td><td align="right">+315 curve @​≤2700</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-4090.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 4090</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-4090.power.pro">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-4090.balanced.record">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-4090.eco.pro">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>387</b></td><td align="center"><b>365</b></td><td align="center"><b>346</b></td></tr><tr><td>Board power</td><td align="center">449 W</td><td align="center">350 W</td><td align="center">300 W</td></tr><tr><td>Efficiency</td><td align="center">0.86 TH/W</td><td align="center">1.04 TH/W</td><td align="center">1.15 TH/W</td></tr><tr><td>Source</td><td align="center"><code>power:pro</code></td><td align="center">Record run</td><td align="center"><code>eco:pro</code></td></tr><tr><td>Power limit</td><td align="center">450 W</td><td align="center">350 W</td><td align="center">300 W</td></tr><tr><td>Core lock</td><td align="center">180–2940 MHz</td><td align="center">180–2790 MHz<br>boost ceiling</td><td align="center">180–2700 MHz<br>boost ceiling</td></tr><tr><td>V/F curve</td><td align="center">35–95 +225<br>96–110 +180<br>111–126 −500</td><td align="center">25–70 +305<br>71–80 +290<br>81–115 +240</td><td align="center">25–70 +315<br>71–74 +290<br>75–115 +240</td></tr><tr><td>Memory</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td></tr><tr><td>Core voltage</td><td align="center">—</td><td align="center">—</td><td align="center">—</td></tr></table>

<b>Power</b>

```
--oc-profile power:pro
```

```
--pl 450 --lock-core 180:2940 --vf-points 35-95:+225/96-110:+180/111-126:-500 --lock-mem 405 --gpu-kernel perf-13
```

<b>Balanced</b>

```
--pl 350 --lock-core 180:2790 --lock-core-mode 1 --vf-points 25-70:+305/71-80:+290/81-115:+240 --lock-mem 405 --gpu-kernel perf-13
```

<b>Eco</b>

```
--oc-profile eco:pro
```

```
--pl 300 --lock-core 180:2700 --lock-core-mode 1 --vf-points 25-70:+315/71-74:+290/75-115:+240 --lock-mem 405 --gpu-kernel perf-13
```

</details>

<table>
<tr><th colspan="7" align="left">RTX 3080 · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>136</b></td><td align="right">263 W</td><td align="right">+220 curve @​≤2100</td><td align="right">810</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-3080.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>135</b></td><td align="right">238 W</td><td align="right">+245 curve @​≤2040</td><td align="right">810</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-3080.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>124</b></td><td align="right">179 W</td><td align="right">+260 curve @​≤1950</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-3080.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 3080</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-3080.power.record">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-3080.balanced.extreme">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-3080.eco.record">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>136</b></td><td align="center"><b>135</b></td><td align="center"><b>124</b></td></tr><tr><td>Board power</td><td align="center">263 W</td><td align="center">238 W</td><td align="center">179 W</td></tr><tr><td>Efficiency</td><td align="center">0.52 TH/W</td><td align="center">0.57 TH/W</td><td align="center">0.69 TH/W</td></tr><tr><td>Source</td><td align="center">Record run</td><td align="center"><code>balanced:extreme</code></td><td align="center">Record run</td></tr><tr><td>Power limit</td><td align="center">320 W</td><td align="center">240 W</td><td align="center">180 W</td></tr><tr><td>Core lock</td><td align="center">210–2100 MHz<br>boost ceiling</td><td align="center">210–2040 MHz<br>boost ceiling</td><td align="center">210–1950 MHz<br>boost ceiling</td></tr><tr><td>V/F curve</td><td align="center">20–70 +220<br>71–82 +200<br>83–94 +185<br>95–106 +170<br>107–126 −500</td><td align="center">20–60 +245<br>61–66 +230<br>67–72 +215<br>73–82 +195<br>83–126 −500</td><td align="center">20–58 +260<br>59–64 +240<br>65–74 +200<br>75–126 −500</td></tr><tr><td>Memory</td><td align="center">lock 810 MHz</td><td align="center">lock 810 MHz</td><td align="center">lock 405 MHz</td></tr><tr><td>Core voltage</td><td align="center">—</td><td align="center">—</td><td align="center">—</td></tr></table>

<b>Power</b>

```
--pl 320 --lock-core 210:2100 --lock-core-mode 1 --vf-points 20-70:+220/71-82:+200/83-94:+185/95-106:+170/107-126:-500 --lock-mem 810
```

<b>Balanced</b>

```
--oc-profile balanced:extreme
```

```
--pl 240 --lock-core 210:2040 --lock-core-mode 1 --vf-points 20-60:+245/61-66:+230/67-72:+215/73-82:+195/83-126:-500 --lock-mem 810 --gpu-kernel perf-13
```

<b>Eco</b>

```
--pl 180 --lock-core 210:1950 --lock-core-mode 1 --vf-points 20-58:+260/59-64:+240/65-74:+200/75-126:-500 --lock-mem 405
```

</details>

<table>
<tr><th colspan="3" align="left">No tuning (for rent)</th></tr>
<tr><th>GPU</th><th>TH/s</th><th>Power</th></tr>
<tr><td><b>RTX 5090</b></td><td align="right"><b>420</b></td><td align="right">400 W</td></tr>
<tr><td></td><td align="right"><b>477</b></td><td align="right">575 W</td></tr>
<tr><td><b>RTX 5080</b></td><td align="right"><b>225</b></td><td align="right">250 W</td></tr>
<tr><td></td><td align="right"><b>239</b></td><td align="right">325 W</td></tr>
<tr><td><b>RTX 5070 Ti</b></td><td align="right"><b>200</b></td><td align="right">250 W</td></tr>
<tr><td></td><td align="right"><b>201</b></td><td align="right">288 W</td></tr>
<tr><td><b>RTX 5070</b></td><td align="right"><b>132</b></td><td align="right">175 W</td></tr>
<tr><td></td><td align="right"><b>139</b></td><td align="right">207 W</td></tr>
<tr><td><b>RTX 5060 Ti</b></td><td align="right"><b>103</b></td><td align="right">150 W</td></tr>
<tr><td></td><td align="right"><b>104</b></td><td align="right">174 W</td></tr>
<tr><td><b>RTX PRO 6000</b></td><td align="right"><b>430</b></td><td align="right">420 W</td></tr>
<tr><td><b>RTX 4090</b></td><td align="right"><b>326</b></td><td align="right">350 W</td></tr>
<tr><td></td><td align="right"><b>356</b></td><td align="right">449 W</td></tr>
<tr><td><b>RTX 3080</b></td><td align="right"><b>114</b></td><td align="right">239 W</td></tr>
<tr><td></td><td align="right"><b>124</b></td><td align="right">313 W</td></tr>
</table>
<!--hashrate:end-->

</div>

<h2 align="center">Tuning</h2>

<p align="center">Add one flag. KatzeMiner sets up your card.</p>

<div align="center">

| Goal | |
|---|---|
| `--oc-profile eco` | less power, less heat |
| `--oc-profile balanced` | **best for 24/7** ★ |
| `--oc-profile power` | maximum hashrate |

Then a level, how deep the tuning goes:

| Level | |
|---|---|
| `:safe` | light touch |
| `:normal` | **default**, fine for most cards |
| `:pro` | further, for good cards |
| `:extreme` | as far as it goes |

Example: `--oc-profile power:pro`. If a card gets unstable, the miner steps it down by itself. Use `:pro` and `:extreme` on a rig you watch. [Details](https://katzeminer.com/docs/overclocking.html)

</div>

<h2 align="center"><img src="https://katzeminer.com/img/github/download.gif" alt="The fun cat slams a big MINE button" width="120"><br>Download</h2>

<p align="center"><a href="https://github.com/katzeminer/katzeminer/releases/latest"><b>Latest release</b></a> · beta · <a href="https://katzeminer.com/docs/quickstart.html">quick start</a></p>

<details open>
<summary><b>Linux</b></summary>

```sh
tar xf katzeminer-*-linux-x86_64.tar.gz && cd katzeminer
./katzeminer -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
# With tuning (needs sudo):
sudo ./katzeminer -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1 --oc-profile balanced
```

[Linux guide](https://katzeminer.com/docs/install-linux.html)
</details>

<details>
<summary><b>Windows</b></summary>

1. Unzip. Open `pearl\start-pearl-kryptex.bat` in Notepad.
2. Set `WALLET=` and `WORKER=`. Save.
3. Double-click it. For tuning, run it as administrator.

[Windows guide](https://katzeminer.com/docs/install-windows.html)
</details>

<details>
<summary><b>HiveOS</b></summary>

1. Flight sheet → miner **Custom**.
2. Installation URL: `katzeminer-VERSION.tar.gz` from [Releases](https://github.com/katzeminer/katzeminer/releases/latest).
3. Miner name `katzeminer`, algorithm `pearl`, wallet `%WAL%/%WORKER_NAME%` (Kryptex) or `%WAL%.%WORKER_NAME%` (other pools).

[Mining OS guide](https://katzeminer.com/docs/hiveos-mmpos.html)
</details>

<details>
<summary><b>mmpOS</b></summary>

1. New **Custom** miner profile.
2. Package URL: `katzeminer-VERSION.tar.gz` from [Releases](https://github.com/katzeminer/katzeminer/releases/latest).
3. Coin PRL, then your pool and wallet.

[Mining OS guide](https://katzeminer.com/docs/hiveos-mmpos.html)
</details>

Replace `YOUR_WALLET` with your address. [Verify downloads](https://katzeminer.com/docs/faq.html#verify-downloads) before running them.

<p align="center"><img src="https://katzeminer.com/img/github/devfee.gif" alt="Katze cranks a conveyor that feeds kibble from graphics cards to a miner in a 99 % bowl, then eats a single kibble himself. 1 % devfee" width="300"></p>

## Docs

[User guide](https://katzeminer.com/docs/guide.html) · [Pools](https://katzeminer.com/docs/pools.html) · [Options](https://katzeminer.com/docs/options.html) · [Overclocking](https://katzeminer.com/docs/overclocking.html) · [API](https://katzeminer.com/docs/api.html) · [Docker](https://katzeminer.com/docs/docker.html) · [Devfee & Privacy](https://katzeminer.com/docs/devfee.html) · [FAQ](https://katzeminer.com/docs/faq.html)

## Community

[katzeminer.com](https://katzeminer.com) · [Discord](https://discord.gg/jQCkXNqNUA) · [Telegram](https://t.me/katzeminer_chat) · Contact: [miner@katze.team](mailto:miner@katze.team), Telegram [@katzeminer](https://t.me/katzeminer) · Bugs: [Issues](https://github.com/katzeminer/katzeminer/issues)

<p align="center"><sub>Mining costs electricity. We promise cats, not profit.</sub></p>
