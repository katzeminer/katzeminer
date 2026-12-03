<p align="center">
  <a href="https://katzeminer.com"><img src="https://katzeminer.com/img/github/banner.gif" alt="KatzeMiner: three miner cats at a mining rig" width="100%"></a>
</p>

<p align="center"><b>Crypto miner. Simple to start.</b><br>
Frontier hashrate · API · Rent profile · 1&nbsp;% devfee</p>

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
<tr><td>Power</td><td align="right"><b>524</b></td><td align="right">485 W</td><td align="right">+350 curve @​2940</td><td align="right">405</td><td align="right">−25 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5090.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>499</b></td><td align="right">400 W</td><td align="right">+360 curve @​2895</td><td align="right">405</td><td align="right">−60 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5090.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>438</b></td><td align="right">323 W</td><td align="right">+350 curve @​2460</td><td align="right">405</td><td align="right">−55 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5090.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 5090</b></summary>

<b>Power</b> · 524 TH/s · 485 W · 1.08 TH/W · built-in profile <code>power:pro</code> · <a href="https://katzeminer.com/#bench=rtx-5090.power.pro">all sources ↗</a>

<table><tr><td>Power limit</td><td>500 W</td></tr><tr><td>Core lock</td><td>2940 MHz</td></tr><tr><td>V/F curve</td><td>45–82 +350</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>−25 mV</td></tr></table>

```
--oc-profile power:pro
```

```
--pl 500 --lock-core 2940 --vf-points 45-82:+350 --lock-mem 405 --vddc-offset=-25 --gpu-kernel perf-12
```

<b>Balanced</b> · 499 TH/s · 400 W · 1.25 TH/W · Record run · <a href="https://katzeminer.com/#bench=rtx-5090.balanced.record">all sources ↗</a>

<table><tr><td>Power limit</td><td>400 W</td></tr><tr><td>Core lock</td><td>2895 MHz</td></tr><tr><td>V/F curve</td><td>45–76 +360</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>−60 mV</td></tr></table>

```
--pl 400 --lock-core 2895 --vf-points 45-76:+360 --lock-mem 405 --vddc-offset=-60 --gpu-kernel perf-12
```

<sub>The miner cannot set the XBAR clock: the options repeat the run as closely as it can.</sub>

<b>Eco</b> · 438 TH/s · 323 W · 1.36 TH/W · built-in profile <code>eco:pro</code> · <a href="https://katzeminer.com/#bench=rtx-5090.eco.pro">all sources ↗</a>

<table><tr><td>Power limit</td><td>400 W</td></tr><tr><td>Core lock</td><td>2460 MHz</td></tr><tr><td>V/F curve</td><td>30–78 +350</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>−55 mV</td></tr></table>

```
--oc-profile eco:pro
```

```
--pl 400 --lock-core 2460 --vf-points 30-78:+350 --lock-mem 405 --vddc-offset=-55 --gpu-kernel perf-12
```

</details>

<table>
<tr><th colspan="7" align="left">RTX 5080 · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>284</b></td><td align="right">339 W</td><td align="right">+525 curve @​≤3255</td><td align="right">7001</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5080.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>249</b></td><td align="right">198 W</td><td align="right">+420 curve</td><td align="right">405</td><td align="right">−40 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5080.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>219</b></td><td align="right">143 W</td><td align="right">+435 curve @​2460</td><td align="right">405</td><td align="right">−40 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5080.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 5080</b></summary>

<b>Power</b> · 284 TH/s · 339 W · 0.84 TH/W · built-in profile <code>power:extreme</code> (next release) · <a href="https://katzeminer.com/#bench=rtx-5080.power.extreme">all sources ↗</a>

<table><tr><td>Power limit</td><td>350 W</td></tr><tr><td>Core lock</td><td>180–3255 MHz · boost ceiling</td></tr><tr><td>V/F curve</td><td>45–90 +525 · 91–95 +455 · 96–100 +370 · 101–126 −500</td></tr><tr><td>Memory</td><td>lock 7001 MHz</td></tr><tr><td>Core voltage</td><td>—</td></tr></table>

```
--oc-profile power:extreme
```

```
--pl 350 --lock-core 180:3255 --lock-core-mode 1 --vf-points 45-90:+525/91-95:+455/96-100:+370/101-126:-500 --lock-mem 7001 --gpu-kernel perf-12
```

<b>Balanced</b> · 249 TH/s · 198 W · 1.26 TH/W · Record run · <a href="https://katzeminer.com/#bench=rtx-5080.balanced.record">all sources ↗</a>

<table><tr><td>Power limit</td><td>250 W</td></tr><tr><td>Core lock</td><td>—</td></tr><tr><td>V/F curve</td><td>20–69 +420 · 70–126 −600</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>−40 mV</td></tr></table>

```
--pl 250 --vf-points 20-69:+420/70-126:-600 --lock-mem 405 --vddc-offset=-40 --gpu-kernel perf-12
```

<sub>The miner cannot set the voltage offset applied under load (the miner sets it at start): the options repeat the run as closely as it can.</sub>

<b>Eco</b> · 219 TH/s · 143 W · 1.53 TH/W · built-in profile <code>eco:pro</code> · <a href="https://katzeminer.com/#bench=rtx-5080.eco.pro">all sources ↗</a>

<table><tr><td>Power limit</td><td>250 W</td></tr><tr><td>Core lock</td><td>2460 MHz</td></tr><tr><td>V/F curve</td><td>20–72 +435</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>−40 mV</td></tr></table>

```
--oc-profile eco:pro
```

```
--pl 250 --lock-core 2460 --vf-points 20-72:+435 --lock-mem 405 --vddc-offset=-40 --gpu-kernel perf-12
```

</details>

<table>
<tr><th colspan="7" align="left">RTX 5070 Ti · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>239</b></td><td align="right">300 W</td><td align="right">+500 curve @​≤3300</td><td align="right">7001</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5070-ti.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>217</b></td><td align="right">198 W</td><td align="right">+460 curve</td><td align="right">405</td><td align="right">−40 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5070-ti.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>199</b></td><td align="right">147 W</td><td align="right">+460 curve</td><td align="right">405</td><td align="right">−40 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5070-ti.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 5070 Ti</b></summary>

<b>Power</b> · 239 TH/s · 300 W · 0.80 TH/W · Record run · <a href="https://katzeminer.com/#bench=rtx-5070-ti.power.record">all sources ↗</a>

<table><tr><td>Power limit</td><td>300 W</td></tr><tr><td>Core lock</td><td>210–3300 MHz · boost ceiling</td></tr><tr><td>V/F curve</td><td>20–94 +500 · 95–99 +400 · 100–126 −500</td></tr><tr><td>Memory</td><td>lock 7001 MHz</td></tr><tr><td>Core voltage</td><td>—</td></tr></table>

```
--pl 300 --lock-core 210:3300 --lock-core-mode 1 --vf-points 20-94:+500/95-99:+400/100-126:-500 --lock-mem 7001 --gpu-kernel perf-12
```

<b>Balanced</b> · 217 TH/s · 198 W · 1.10 TH/W · Record run · <a href="https://katzeminer.com/#bench=rtx-5070-ti.balanced.record">all sources ↗</a>

<table><tr><td>Power limit</td><td>250 W</td></tr><tr><td>Core lock</td><td>—</td></tr><tr><td>V/F curve</td><td>20–78 +460 · 79–126 −500</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>−40 mV</td></tr></table>

```
--pl 250 --vf-points 20-78:+460/79-126:-500 --lock-mem 405 --vddc-offset=-40 --gpu-kernel perf-12
```

<sub>The miner cannot set the voltage offset applied under load (the miner sets it at start): the options repeat the run as closely as it can.</sub>

<b>Eco</b> · 199 TH/s · 147 W · 1.35 TH/W · Record run · <a href="https://katzeminer.com/#bench=rtx-5070-ti.eco.record">all sources ↗</a>

<table><tr><td>Power limit</td><td>250 W</td></tr><tr><td>Core lock</td><td>—</td></tr><tr><td>V/F curve</td><td>20–66 +460 · 67–126 −500</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>−40 mV</td></tr></table>

```
--pl 250 --vf-points 20-66:+460/67-126:-500 --lock-mem 405 --vddc-offset=-40 --gpu-kernel perf-12
```

<sub>The miner cannot set the voltage offset applied under load (the miner sets it at start): the options repeat the run as closely as it can.</sub>

</details>

<table>
<tr><th colspan="7" align="left">RTX 5060 Ti · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>124</b></td><td align="right">180 W</td><td align="right">+550 curve</td><td align="right">stock</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5060-ti.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>120</b></td><td align="right">133 W</td><td align="right">+610 curve @​≤3195</td><td align="right">7001</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5060-ti.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>110</b></td><td align="right">90 W</td><td align="right">+600 curve @​≤2910</td><td align="right">810</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5060-ti.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 5060 Ti</b></summary>

<b>Power</b> · 124 TH/s · 180 W · 0.69 TH/W · built-in profile <code>power:extreme</code> (next release) · <a href="https://katzeminer.com/#bench=rtx-5060-ti.power.extreme">all sources ↗</a>

<table><tr><td>Power limit</td><td>180 W</td></tr><tr><td>Core lock</td><td>—</td></tr><tr><td>V/F curve</td><td>45–98 +550</td></tr><tr><td>Memory</td><td>stock</td></tr><tr><td>Core voltage</td><td>—</td></tr></table>

```
--oc-profile power:extreme
```

```
--pl 180 --vf-points 45-98:+550 --gpu-kernel perf-12
```

<b>Balanced</b> · 120 TH/s · 133 W · 0.90 TH/W · Record run · <a href="https://katzeminer.com/#bench=rtx-5060-ti.balanced.record">all sources ↗</a>

<table><tr><td>Power limit</td><td>180 W</td></tr><tr><td>Core lock</td><td>210–3195 MHz · boost ceiling</td></tr><tr><td>V/F curve</td><td>20–92 +610 · 93–126 −500</td></tr><tr><td>Memory</td><td>lock 7001 MHz</td></tr><tr><td>Core voltage</td><td>—</td></tr></table>

```
--pl 180 --lock-core 210:3195 --lock-core-mode 1 --vf-points 20-92:+610/93-126:-500 --lock-mem 7001 --gpu-kernel perf-12
```

<b>Eco</b> · 110 TH/s · 90 W · 1.22 TH/W · Record run · <a href="https://katzeminer.com/#bench=rtx-5060-ti.eco.record">all sources ↗</a>

<table><tr><td>Power limit</td><td>180 W</td></tr><tr><td>Core lock</td><td>210–2910 MHz · boost ceiling</td></tr><tr><td>V/F curve</td><td>20–85 +600 · 86–126 −600</td></tr><tr><td>Memory</td><td>lock 810 MHz</td></tr><tr><td>Core voltage</td><td>—</td></tr></table>

```
--pl 180 --lock-core 210:2910 --lock-core-mode 1 --vf-points 20-85:+600/86-126:-600 --lock-mem 810 --gpu-kernel perf-12
```

</details>

<table>
<tr><th colspan="7" align="left">RTX PRO 6000 · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>579</b></td><td align="right">575 W</td><td align="right">+510 curve @​≤3060</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-pro-6000.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>539</b></td><td align="right">500 W</td><td align="right">+480 curve @​≤3075</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-pro-6000.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>397</b></td><td align="right">300 W</td><td align="right">+450 curve @​≤3075</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-pro-6000.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX PRO 6000</b></summary>

<b>Power</b> · 579 TH/s · 575 W · 1.01 TH/W · built-in profile <code>power:extreme</code> (next release) · <a href="https://katzeminer.com/#bench=rtx-pro-6000.power.extreme">all sources ↗</a>

<table><tr><td>Power limit</td><td>575 W</td></tr><tr><td>Core lock</td><td>210–3060 MHz</td></tr><tr><td>V/F curve</td><td>60–77 +510 · 78–126 −700</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>—</td></tr></table>

```
--oc-profile power:extreme
```

```
--pl 575 --lock-core 210:3060 --vf-points 60-77:+510/78-126:-700 --lock-mem 405 --gpu-kernel perf-12
```

<b>Balanced</b> · 539 TH/s · 500 W · 1.08 TH/W · Record run · <a href="https://katzeminer.com/#bench=rtx-pro-6000.balanced.record">all sources ↗</a>

<table><tr><td>Power limit</td><td>500 W</td></tr><tr><td>Core lock</td><td>180–3075 MHz · boost ceiling</td></tr><tr><td>V/F curve</td><td>30–95 +480</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>—</td></tr></table>

```
--pl 500 --lock-core 180:3075 --lock-core-mode 1 --vf-points 30-95:+480 --lock-mem 405 --fan 95 --gpu-kernel perf-12
```

<b>Eco</b> · 397 TH/s · 300 W · 1.32 TH/W · built-in profile <code>eco:pro</code> · <a href="https://katzeminer.com/#bench=rtx-pro-6000.eco.pro">all sources ↗</a>

<table><tr><td>Power limit</td><td>300 W</td></tr><tr><td>Core lock</td><td>180–3075 MHz · boost ceiling</td></tr><tr><td>V/F curve</td><td>15–80 +450</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>—</td></tr></table>

```
--oc-profile eco:pro
```

```
--pl 300 --lock-core 180:3075 --lock-core-mode 1 --vf-points 15-80:+450 --lock-mem 405 --gpu-kernel perf-12
```

</details>

<table>
<tr><th colspan="7" align="left">RTX 4090 · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>398</b></td><td align="right">440 W</td><td align="right">+240 curve @​≤2940</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-4090.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>377</b></td><td align="right">350 W</td><td align="right">+305 curve @​≤2790</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-4090.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>358</b></td><td align="right">300 W</td><td align="right">+315 curve @​≤2700</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-4090.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 4090</b></summary>

<b>Power</b> · 398 TH/s · 440 W · 0.90 TH/W · built-in profile <code>power:pro</code> · <a href="https://katzeminer.com/#bench=rtx-4090.power.pro">all sources ↗</a>

<table><tr><td>Power limit</td><td>450 W</td></tr><tr><td>Core lock</td><td>180–2940 MHz</td></tr><tr><td>V/F curve</td><td>35–95 +240 · 96–115 +200</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>—</td></tr></table>

```
--oc-profile power:pro
```

```
--pl 450 --lock-core 180:2940 --vf-points 35-95:+240/96-115:+200 --lock-mem 405 --gpu-kernel perf-2
```

<b>Balanced</b> · 377 TH/s · 350 W · 1.08 TH/W · built-in profile <code>balanced:pro</code> · <a href="https://katzeminer.com/#bench=rtx-4090.balanced.pro">all sources ↗</a>

<table><tr><td>Power limit</td><td>350 W</td></tr><tr><td>Core lock</td><td>180–2790 MHz · boost ceiling</td></tr><tr><td>V/F curve</td><td>25–70 +305 · 71–80 +290 · 81–115 +240</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>—</td></tr></table>

```
--oc-profile balanced:pro
```

```
--pl 350 --lock-core 180:2790 --lock-core-mode 1 --vf-points 25-70:+305/71-80:+290/81-115:+240 --lock-mem 405 --gpu-kernel eff-2
```

<b>Eco</b> · 358 TH/s · 300 W · 1.19 TH/W · built-in profile <code>eco:pro</code> · <a href="https://katzeminer.com/#bench=rtx-4090.eco.pro">all sources ↗</a>

<table><tr><td>Power limit</td><td>300 W</td></tr><tr><td>Core lock</td><td>180–2700 MHz · boost ceiling</td></tr><tr><td>V/F curve</td><td>25–70 +315 · 71–74 +290 · 75–115 +240</td></tr><tr><td>Memory</td><td>lock 405 MHz</td></tr><tr><td>Core voltage</td><td>—</td></tr></table>

```
--oc-profile eco:pro
```

```
--pl 300 --lock-core 180:2700 --lock-core-mode 1 --vf-points 25-70:+315/71-74:+290/75-115:+240 --lock-mem 405 --gpu-kernel eff-2
```

</details>

<table>
<tr><th colspan="3" align="left">No tuning (for rent)</th></tr>
<tr><th>GPU</th><th>TH/s</th><th>Power</th></tr>
<tr><td><b>RTX 5090</b></td><td align="right"><b>396</b></td><td align="right">400 W</td></tr>
<tr><td></td><td align="right"><b>467</b></td><td align="right">500 W</td></tr>
<tr><td></td><td align="right"><b>482</b></td><td align="right">575 W</td></tr>
<tr><td><b>RTX 5080</b></td><td align="right"><b>227</b></td><td align="right">250 W</td></tr>
<tr><td></td><td align="right"><b>237</b></td><td align="right">285 W</td></tr>
<tr><td></td><td align="right"><b>242</b></td><td align="right">334 W</td></tr>
<tr><td><b>RTX 5070 Ti</b></td><td align="right"><b>200</b></td><td align="right">250 W</td></tr>
<tr><td></td><td align="right"><b>202</b></td><td align="right">270 W</td></tr>
<tr><td></td><td align="right"><b>203</b></td><td align="right">288 W</td></tr>
<tr><td><b>RTX 5060 Ti</b></td><td align="right"><b>106</b></td><td align="right">174 W</td></tr>
<tr><td><b>RTX PRO 6000</b></td><td align="right"><b>454</b></td><td align="right">420 W</td></tr>
<tr><td><b>RTX 4090</b></td><td align="right"><b>309</b></td><td align="right">300 W</td></tr>
<tr><td></td><td align="right"><b>330</b></td><td align="right">350 W</td></tr>
<tr><td></td><td align="right"><b>358</b></td><td align="right">450 W</td></tr>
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
| `:safe` | gentle, basic settings only |
| `:normal` | **default**, fine for most cards |
| `:pro` | pushed further, for good chips |

Like `--oc-profile balanced` (24/7) or `--oc-profile power:pro`. Use `:pro` only while watching the rig — an unstable card steps down a level by itself. [Details](https://katzeminer.com/docs/overclocking.html)

</div>

<h2 align="center"><img src="https://katzeminer.com/img/github/download.gif" alt="The fun cat slams a big MINE button" width="120"><br>Download</h2>

<p align="center"><a href="https://github.com/katzeminer/katzeminer/releases/latest"><b>Latest release</b></a> · beta · <a href="https://katzeminer.com/docs/quickstart.html">five-minute quick start</a></p>

<details open>
<summary><b>Linux</b></summary>

```sh
tar xf katzeminer-*-linux-x86_64.tar.gz && cd katzeminer
./katzeminer -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
# With built-in 24/7 overclocking (needs sudo):
sudo ./katzeminer -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1 --oc-profile balanced
```

[Linux guide](https://katzeminer.com/docs/install-linux.html)
</details>

<details>
<summary><b>Windows</b></summary>

1. Unzip. Open `pearl\start-pearl-kryptex.bat` in Notepad.
2. Set `WALLET=` and `WORKER=`. Save.
3. Double-click it (Run as administrator for overclocking).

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

[katzeminer.com](https://katzeminer.com) · [Discord](https://discord.gg/jQCkXNqNUA) · [Telegram](https://t.me/katzeminer_chat) · Bugs and questions: [Issues](https://github.com/katzeminer/katzeminer/issues) (include version, OS, driver, card and log lines; remove wallets and tokens)

<p align="center"><sub>Mining costs electricity. We promise cats, not profit.</sub></p>
