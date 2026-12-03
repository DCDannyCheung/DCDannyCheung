<div align="center">

<!-- Animated Header -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:58a6ff,100:1f6feb&height=220&section=header&text=DCDannyCheung&fontSize=75&fontColor=ffffff&fontAlignY=38&desc=%20&animation=twinkling" />

</div>

<div align="center">

<strong>Satellite Engineering · FPGA · Embedded Systems</strong>

</div>

## Interactive Orbit Demo

<a href="https://dcdannycheung.github.io/DCDannyCheung/"><img src="orbit-animation.gif" width="520" alt="Keplerian orbit animation. Opens the interactive ECI-to-perifocal demo." /></a>

[**Open the interactive ECI → Perifocal demo ↗**](https://dcdannycheung.github.io/DCDannyCheung/) to explore how three rotations relate the Earth-centered inertial frame to the orbital plane. The animation above shows a Keplerian orbit from this repository.

## Engineering Projects

### Orbital Mechanics

| Project | What it covers |
| --- | --- |
| [GMAT Rendezvous](https://github.com/DCDannyCheung/gmat-rendezvous) | Low Earth orbit phasing, impulsive maneuvers, and differential correction. |

### FPGA and Hardware Design

| Project | What it covers |
| --- | --- |
| [AD5791 Waveform Generator](https://github.com/DCDannyCheung/fpga-ad5791-waveform-generator) | FPGA waveform generation and SPI timing for a precision DAC. |
| [AX309 / AN108 Signal Display](https://github.com/DCDannyCheung/ax309-an108-signal-display) | ADC/DAC experiments and VGA waveform visualization. |
| [FPGA Power Tree](https://github.com/DCDannyCheung/fpga-power-tree) | Supply rail planning, regulator selection, and sequencing. |

### Embedded Systems and IoT

| Project | What it covers |
| --- | --- |
| [GPS Remote Controller](https://github.com/DCDannyCheung/gps-remote-controller) | GPS serial reception, DMA buffering, and display integration. |
| [STM32 Environmental Sensors](https://github.com/DCDannyCheung/stm32-environment-sensors) | AHT20 and BMP280 drivers and I²C bring-up. |
| [ADP910 Pressure Sensor](https://github.com/DCDannyCheung/stm32-adp910-pressure-sensor) | Differential-pressure sensing and I²C frame debugging. |
| [MQTT Environmental Monitor](https://github.com/DCDannyCheung/mqtt-environment-monitor) | Sensor acquisition, ESP networking, and MQTT reporting. |
| [STM32 Pet Feeder](https://github.com/DCDannyCheung/stm32-pet-feeder) | Motor control, local input, and OLED feedback. |
| [STM32 Voice-Controlled Car](https://github.com/DCDannyCheung/stm32-voice-controlled-car) | Serial voice commands and motor speed control. |

*AI assisted with organizing this portfolio and preparing the documentation.*

---

<!-- Orbit Animation -->
<div align="center">

## 🛰️ Kepler Elliptical Orbit

**正在学习：轨道方程 (Orbital Equations)**

| 公式 | 说明 |
|:----:|:----:|
| `r = a(1 - e²) / (1 + e·cos ν)` | 轨道方程 — 真近点角 ν 到轨道半径 r |
| `M = E - e·sin E` | 开普勒方程 — 平近点角 M ↔ 偏近点角 E |
| `tan(ν/2) = √((1+e)/(1-e)) · tan(E/2)` | 近点角变换 — 偏近点角 E → 真近点角 ν |
| `v = √(μ(2/r - 1/a))` | 活力公式 (Vis-Viva) — 瞬时速度 v |
| `T = 2π√(a³/μ)` | 开普勒第三定律 — 轨道周期 T |

动画演示了开普勒第二定律（等面积定律）：卫星在近地点速度最快，在远地点速度最慢。

**🛠️ 生成方式**

用 Python + matplotlib 从轨道方程直接求解并渲染，源码在 [`generate_orbit_gif.py`](generate_orbit_gif.py)：

```python
# 1) 数值求解开普勒方程 M = E - e·sin(E)（Newton-Raphson）
E = solve_kepler(M, e)

# 2) 由偏近点角变换得真近点角
nu = 2 * arctan2(sqrt(1+e)·sin(E/2), sqrt(1-e)·cos(E/2))

# 3) 轨道方程求半径，再转直角坐标
r = a(1-e²) / (1 + e·cos(nu))
x, y = r·cos(nu), r·sin(nu)
```

参数：半长轴 `a = 1.0`、离心率 `e = 0.5`。改这两个值就能生成不同轨道。

</div>

---

<!-- About Section -->
## 🧑‍💻 About Me

```yaml
name: DCDannyCheung
location: 🌏 China
current_focus: Orbital mechanics & Kepler's laws
code_motto: "Code is poetry, keep it clean."
hobbies: [coding, orbital mechanics, gaming, exploring new tech]
```

---

<!-- Tech Stack -->
## 🛠️ Tech Stack

<table>
<tr>
<td align="center" width="50%">

### 💻 Languages

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<br/>
<img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />

</td>
<td align="center" width="50%">

### ⚙️ Frameworks & Tools

<img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white" alt="Vue.js" />
<br/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />

</td>
</tr>
</table>

---

<!-- GitHub Stats -->
## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=DCDannyCheung&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=1f6feb&text_color=c9d1d9" alt="GitHub Stats" />

<img height="170" src="https://github-readme-streak-stats.herokuapp.com?user=DCDannyCheung&theme=tokyonight&hide_border=true&background=0D1117&ring=58A6FF&fire=1F6FEB&currStreakLabel=58A6FF&sideLabels=C9D1D9&dates=C9D1D9&currStreakNum=C9D1D9" alt="GitHub Streak" />

<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=DCDannyCheung&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9" alt="Top Languages" />

<!-- Activity Graph -->
<img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=DCDannyCheung&theme=github-compact&hide_border=true&bg_color=0d1117&color=58a6ff&line=1f6feb&point=c9d1d9" alt="Activity Graph" />

</div>

---

<!-- Trophies -->
## 🏆 GitHub Trophies

<div align="center">

<img src="https://github-profile-trophy.vercel.app/?username=DCDannyCheung&theme=algolia&no-border=true&no-bg=true&margin-w=8&margin-h=8&row=2" alt="Trophies" />

</div>

---

<!-- Connect With Me -->
## 🤝 Connect With Me

<div align="center">

<a href="https://github.com/DCDannyCheung">
  <img src="https://img.shields.io/badge/GitHub-DCDannyCheung-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>

</div>

---

<!-- Profile Views Counter -->
<div align="center">

<img src="https://komarev.com/ghpvc/?username=DCDannyCheung&label=Profile%20Views&color=58a6ff&style=for-the-badge&label=Visitors" alt="Profile Views" />

</div>

---

<!-- Footer -->
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:58a6ff,100:1f6feb&height=120&section=footer" />

</div>

<!-- Little secret -->
<!-- 💙 Thanks for scrolling all the way down -->
