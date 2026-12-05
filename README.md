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
<tr><td>Power</td><td align="right"><b>519</b></td><td align="right">473 W</td><td align="right">+375 curve @​2940</td><td align="right">405</td><td align="right">−25 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5090.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>499</b></td><td align="right">400 W</td><td align="right">+360 curve @​2895</td><td align="right">405</td><td align="right">−60 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5090.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>443</b></td><td align="right">334 W</td><td align="right">+435 curve @​2550</td><td align="right">405</td><td align="right">−65 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5090.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 5090</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5090.power.record">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5090.balanced.record">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5090.eco.extreme">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>519</b></td><td align="center"><b>499</b></td><td align="center"><b>443</b></td></tr><tr><td>Board power</td><td align="center">473 W</td><td align="center">400 W</td><td align="center">334 W</td></tr><tr><td>Efficiency</td><td align="center">1.10 TH/W</td><td align="center">1.25 TH/W</td><td align="center">1.33 TH/W</td></tr><tr><td>Source</td><td align="center">Record run</td><td align="center">Record run</td><td align="center"><code>eco:extreme</code><br><sub>next release</sub></td></tr><tr><td>Power limit</td><td align="center">550 W</td><td align="center">400 W</td><td align="center">400 W</td></tr><tr><td>Core lock</td><td align="center">2940 MHz</td><td align="center">2895 MHz</td><td align="center">2550 MHz</td></tr><tr><td>V/F curve</td><td align="center">45–82 +375</td><td align="center">45–76 +360</td><td align="center">15–72 +435<br>73–126 −500</td></tr><tr><td>Memory</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td></tr><tr><td>Core voltage</td><td align="center">−25 mV</td><td align="center">−60 mV</td><td align="center">−65 mV</td></tr><tr><td>Not set by the miner</td><td align="center">the XBAR clock; the voltage offset applied under load (the miner sets it at start)</td><td align="center">the XBAR clock</td><td align="center">—</td></tr></table>

<b>Power</b>

```
--pl 550 --lock-core 2940 --vf-points 45-82:+375 --lock-mem 405 --vddc-offset=-25 --gpu-kernel perf-12
```

<b>Balanced</b>

```
--pl 400 --lock-core 2895 --vf-points 45-76:+360 --lock-mem 405 --vddc-offset=-60 --gpu-kernel perf-12
```

<b>Eco</b>

```
--oc-profile eco:extreme
```

```
--pl 400 --lock-core 2550 --vf-points 15-72:+435/73-126:-500 --lock-mem 405 --vddc-offset=-65 --gpu-kernel perf-12
```

</details>

<table>
<tr><th colspan="7" align="left">RTX 5080 · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>283</b></td><td align="right">315 W</td><td align="right">+525 curve @​≤3255</td><td align="right">7001</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5080.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>254</b></td><td align="right">218 W</td><td align="right">+540 curve @​≤2925</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5080.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>230</b></td><td align="right">161 W</td><td align="right">+500 curve @​2640</td><td align="right">405</td><td align="right">−45 mV</td><td><a href="https://katzeminer.com/#bench=rtx-5080.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 5080</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5080.power.extreme">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5080.balanced.extreme">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5080.eco.extreme">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>283</b></td><td align="center"><b>254</b></td><td align="center"><b>230</b></td></tr><tr><td>Board power</td><td align="center">315 W</td><td align="center">218 W</td><td align="center">161 W</td></tr><tr><td>Efficiency</td><td align="center">0.90 TH/W</td><td align="center">1.17 TH/W</td><td align="center">1.43 TH/W</td></tr><tr><td>Source</td><td align="center"><code>power:extreme</code><br><sub>next release</sub></td><td align="center"><code>balanced:extreme</code><br><sub>next release</sub></td><td align="center"><code>eco:extreme</code><br><sub>next release</sub></td></tr><tr><td>Power limit</td><td align="center">350 W</td><td align="center">250 W</td><td align="center">250 W</td></tr><tr><td>Core lock</td><td align="center">180–3255 MHz<br>boost ceiling</td><td align="center">180–2925 MHz<br>boost ceiling</td><td align="center">2640 MHz</td></tr><tr><td>V/F curve</td><td align="center">45–90 +525<br>91–95 +455<br>96–100 +370<br>101–126 −500</td><td align="center">20–72 +540<br>73–78 +490<br>79–126 −700</td><td align="center">20–68 +500<br>69–126 −700</td></tr><tr><td>Memory</td><td align="center">lock 7001 MHz</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td></tr><tr><td>Core voltage</td><td align="center">—</td><td align="center">—</td><td align="center">−45 mV</td></tr></table>

<b>Power</b>

```
--oc-profile power:extreme
```

```
--pl 350 --lock-core 180:3255 --lock-core-mode 1 --vf-points 45-90:+525/91-95:+455/96-100:+370/101-126:-500 --lock-mem 7001 --gpu-kernel perf-12
```

<b>Balanced</b>

```
--oc-profile balanced:extreme
```

```
--pl 250 --lock-core 180:2925 --lock-core-mode 1 --vf-points 20-72:+540/73-78:+490/79-126:-700 --lock-mem 405 --gpu-kernel perf-12
```

<b>Eco</b>

```
--oc-profile eco:extreme
```

```
--pl 250 --lock-core 2640 --vf-points 20-68:+500/69-126:-700 --lock-mem 405 --vddc-offset=-45 --gpu-kernel perf-12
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

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5070-ti.power.record">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5070-ti.balanced.record">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5070-ti.eco.record">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>239</b></td><td align="center"><b>217</b></td><td align="center"><b>199</b></td></tr><tr><td>Board power</td><td align="center">300 W</td><td align="center">198 W</td><td align="center">147 W</td></tr><tr><td>Efficiency</td><td align="center">0.80 TH/W</td><td align="center">1.10 TH/W</td><td align="center">1.35 TH/W</td></tr><tr><td>Source</td><td align="center">Record run</td><td align="center">Record run</td><td align="center">Record run</td></tr><tr><td>Power limit</td><td align="center">300 W</td><td align="center">250 W</td><td align="center">250 W</td></tr><tr><td>Core lock</td><td align="center">210–3300 MHz<br>boost ceiling</td><td align="center">—</td><td align="center">—</td></tr><tr><td>V/F curve</td><td align="center">20–94 +500<br>95–99 +400<br>100–126 −500</td><td align="center">20–78 +460<br>79–126 −500</td><td align="center">20–66 +460<br>67–126 −500</td></tr><tr><td>Memory</td><td align="center">lock 7001 MHz</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td></tr><tr><td>Core voltage</td><td align="center">—</td><td align="center">−40 mV</td><td align="center">−40 mV</td></tr><tr><td>Not set by the miner</td><td align="center">—</td><td align="center">the voltage offset applied under load (the miner sets it at start)</td><td align="center">the voltage offset applied under load (the miner sets it at start)</td></tr></table>

<b>Power</b>

```
--pl 300 --lock-core 210:3300 --lock-core-mode 1 --vf-points 20-94:+500/95-99:+400/100-126:-500 --lock-mem 7001 --gpu-kernel perf-12
```

<b>Balanced</b>

```
--pl 250 --vf-points 20-78:+460/79-126:-500 --lock-mem 405 --vddc-offset=-40 --gpu-kernel perf-12
```

<b>Eco</b>

```
--pl 250 --vf-points 20-66:+460/67-126:-500 --lock-mem 405 --vddc-offset=-40 --gpu-kernel perf-12
```

</details>

<table>
<tr><th colspan="7" align="left">RTX 5060 Ti · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>124</b></td><td align="right">180 W</td><td align="right">+550 curve</td><td align="right">stock</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5060-ti.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>120</b></td><td align="right">139 W</td><td align="right">+625 curve @​≤3210</td><td align="right">7001</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5060-ti.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>110</b></td><td align="right">101 W</td><td align="right">+635 curve @​≤2940</td><td align="right">810</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-5060-ti.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 5060 Ti</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5060-ti.power.extreme">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5060-ti.balanced.record">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-5060-ti.eco.record">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>124</b></td><td align="center"><b>120</b></td><td align="center"><b>110</b></td></tr><tr><td>Board power</td><td align="center">180 W</td><td align="center">139 W</td><td align="center">101 W</td></tr><tr><td>Efficiency</td><td align="center">0.69 TH/W</td><td align="center">0.86 TH/W</td><td align="center">1.09 TH/W</td></tr><tr><td>Source</td><td align="center"><code>power:extreme</code><br><sub>next release</sub></td><td align="center">Record run</td><td align="center">Record run</td></tr><tr><td>Power limit</td><td align="center">180 W</td><td align="center">180 W</td><td align="center">180 W</td></tr><tr><td>Core lock</td><td align="center">—</td><td align="center">210–3210 MHz<br>boost ceiling</td><td align="center">210–2940 MHz<br>boost ceiling</td></tr><tr><td>V/F curve</td><td align="center">45–98 +550</td><td align="center">20–92 +625<br>93–126 −500</td><td align="center">20–84 +635<br>85–126 −600</td></tr><tr><td>Memory</td><td align="center">stock</td><td align="center">lock 7001 MHz</td><td align="center">lock 810 MHz</td></tr><tr><td>Core voltage</td><td align="center">—</td><td align="center">—</td><td align="center">—</td></tr></table>

<b>Power</b>

```
--oc-profile power:extreme
```

```
--pl 180 --vf-points 45-98:+550 --gpu-kernel perf-12
```

<b>Balanced</b>

```
--pl 180 --lock-core 210:3210 --lock-core-mode 1 --vf-points 20-92:+625/93-126:-500 --lock-mem 7001 --gpu-kernel perf-12
```

<b>Eco</b>

```
--pl 180 --lock-core 210:2940 --lock-core-mode 1 --vf-points 20-84:+635/85-126:-600 --lock-mem 810 --gpu-kernel perf-12
```

</details>

<table>
<tr><th colspan="7" align="left">RTX PRO 6000 · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>579</b></td><td align="right">575 W</td><td align="right">+510 curve @​≤3060</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-pro-6000.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>539</b></td><td align="right">500 W</td><td align="right">+480 curve @​≤3075</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-pro-6000.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>411</b></td><td align="right">300 W</td><td align="right">+560 curve @​≤3075</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-pro-6000.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX PRO 6000</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-pro-6000.power.extreme">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-pro-6000.balanced.record">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-pro-6000.eco.extreme">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>579</b></td><td align="center"><b>539</b></td><td align="center"><b>411</b></td></tr><tr><td>Board power</td><td align="center">575 W</td><td align="center">500 W</td><td align="center">300 W</td></tr><tr><td>Efficiency</td><td align="center">1.01 TH/W</td><td align="center">1.08 TH/W</td><td align="center">1.37 TH/W</td></tr><tr><td>Source</td><td align="center"><code>power:extreme</code><br><sub>next release</sub></td><td align="center">Record run</td><td align="center"><code>eco:extreme</code><br><sub>next release</sub></td></tr><tr><td>Power limit</td><td align="center">575 W</td><td align="center">500 W</td><td align="center">300 W</td></tr><tr><td>Core lock</td><td align="center">210–3060 MHz</td><td align="center">180–3075 MHz<br>boost ceiling</td><td align="center">180–3075 MHz<br>boost ceiling</td></tr><tr><td>V/F curve</td><td align="center">60–77 +510<br>78–126 −700</td><td align="center">30–95 +480</td><td align="center">10–70 +560<br>71–80 +500<br>81–95 +440<br>96–126 −400</td></tr><tr><td>Memory</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td></tr><tr><td>Core voltage</td><td align="center">—</td><td align="center">—</td><td align="center">—</td></tr></table>

<b>Power</b>

```
--oc-profile power:extreme
```

```
--pl 575 --lock-core 210:3060 --vf-points 60-77:+510/78-126:-700 --lock-mem 405 --gpu-kernel perf-12
```

<b>Balanced</b>

```
--pl 500 --lock-core 180:3075 --lock-core-mode 1 --vf-points 30-95:+480 --lock-mem 405 --fan 95 --gpu-kernel perf-12
```

<b>Eco</b>

```
--oc-profile eco:extreme
```

```
--pl 300 --lock-core 180:3075 --lock-core-mode 1 --vf-points 10-70:+560/71-80:+500/81-95:+440/96-126:-400 --lock-mem 405 --gpu-kernel perf-12
```

</details>

<table>
<tr><th colspan="7" align="left">RTX 4090 · Tuned</th></tr>
<tr><th>Mode</th><th>TH/s</th><th>Power</th><th>Core</th><th>Mem</th><th>Volt</th><th>⚙</th></tr>
<tr><td>Power</td><td align="right"><b>393</b></td><td align="right">449 W</td><td align="right">+325 curve @​≤2955</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-4090.power">details</a></td></tr>
<tr><td>Balanced</td><td align="right"><b>370</b></td><td align="right">349 W</td><td align="right">+325 curve @​≤2820</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-4090.balanced">details</a></td></tr>
<tr><td>Eco</td><td align="right"><b>353</b></td><td align="right">300 W</td><td align="right">+330 curve @​≤2700</td><td align="right">405</td><td align="right">—</td><td><a href="https://katzeminer.com/#bench=rtx-4090.eco">details</a></td></tr>
</table>

<details>
<summary><b>⚙ Settings and miner options · RTX 4090</b></summary>

<table><tr><th width="22%"></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-4090.power.extreme">Power</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-4090.balanced.extreme">Balanced</a></th><th width="26%"><a href="https://katzeminer.com/#bench=rtx-4090.eco.record">Eco</a></th></tr><tr><td>TH/s</td><td align="center"><b>393</b></td><td align="center"><b>370</b></td><td align="center"><b>353</b></td></tr><tr><td>Board power</td><td align="center">449 W</td><td align="center">349 W</td><td align="center">300 W</td></tr><tr><td>Efficiency</td><td align="center">0.88 TH/W</td><td align="center">1.06 TH/W</td><td align="center">1.18 TH/W</td></tr><tr><td>Source</td><td align="center"><code>power:extreme</code><br><sub>next release</sub></td><td align="center"><code>balanced:extreme</code><br><sub>next release</sub></td><td align="center">Record run</td></tr><tr><td>Power limit</td><td align="center">450 W</td><td align="center">350 W</td><td align="center">300 W</td></tr><tr><td>Core lock</td><td align="center">180–2955 MHz<br>boost ceiling</td><td align="center">180–2820 MHz<br>boost ceiling</td><td align="center">180–2700 MHz<br>boost ceiling</td></tr><tr><td>V/F curve</td><td align="center">25–70 +325<br>71–74 +300<br>75–78 +285<br>79–83 +265<br>84–104 +250<br>105–126 −500</td><td align="center">25–70 +325<br>71–74 +300<br>75–78 +290<br>79–82 +270<br>83–96 +240<br>97–126 −500</td><td align="center">25–70 +330<br>71–74 +305<br>75–115 +255</td></tr><tr><td>Memory</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td><td align="center">lock 405 MHz</td></tr><tr><td>Core voltage</td><td align="center">—</td><td align="center">—</td><td align="center">—</td></tr></table>

<b>Power</b>

```
--oc-profile power:extreme
```

```
--pl 450 --lock-core 180:2955 --lock-core-mode 1 --vf-points 25-70:+325/71-74:+300/75-78:+285/79-83:+265/84-104:+250/105-126:-500 --lock-mem 405 --gpu-kernel perf-2
```

<b>Balanced</b>

```
--oc-profile balanced:extreme
```

```
--pl 350 --lock-core 180:2820 --lock-core-mode 1 --vf-points 25-70:+325/71-74:+300/75-78:+290/79-82:+270/83-96:+240/97-126:-500 --lock-mem 405 --gpu-kernel eff-2
```

<b>Eco</b>

```
--pl 300 --lock-core 180:2700 --lock-core-mode 1 --vf-points 25-70:+330/71-74:+305/75-115:+255 --lock-mem 405 --gpu-kernel eff-2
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
<tr><td><b>RTX 4090</b></td><td align="right"><b>314</b></td><td align="right">300 W</td></tr>
<tr><td></td><td align="right"><b>334</b></td><td align="right">350 W</td></tr>
<tr><td></td><td align="right"><b>361</b></td><td align="right">449 W</td></tr>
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

[katzeminer.com](https://katzeminer.com) · [Discord](https://discord.gg/jQCkXNqNUA) · [Telegram](https://t.me/katzeminer_chat) · Contact: [miner@katze.team](mailto:miner@katze.team), Telegram [@katzeminer](https://t.me/katzeminer) · Bugs and questions: [Issues](https://github.com/katzeminer/katzeminer/issues) (include version, OS, driver, card and log lines; remove wallets and tokens)

<p align="center"><sub>Mining costs electricity. We promise cats, not profit.</sub></p>
