<div id="top" align="center">

<!-- Animated OS Hero Banner -->
<a href="#_"><img src="./assets/os-banner.svg" alt="White Wolf OS Beta Banner" width="100%"/></a>

<br/>

<!-- Animated Typing Tagline -->
<a href="#_"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=16&duration=3000&pause=900&color=38BDF8&center=true&vCenter=true&width=760&lines=Lightweight+Operating+System+Prototype+%E2%80%A2+Python+3+%2B+Eel;Real-Time+Hardware+Telemetry+%E2%80%A2+Glassmorphism+Web+Desktop;Engineered+by+White+Wolf+Team" alt="Typing SVG"/></a>

<br/><br/>

<!-- Badges -->
[![Python](https://img.shields.io/badge/Python-3.10+-00599C?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Frontend](https://img.shields.io/badge/UI-HTML%20%7C%20CSS%20%7C%20JS-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#-core-subsystems)
[![Bridge](https://img.shields.io/badge/Bridge-Eel%20IPC-0EA5E9?style=for-the-badge&logo=fastapi&logoColor=white)](https://github.com/python-eel/Eel)
[![Team](https://img.shields.io/badge/Team-White%20Wolf-F59E0B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ZiadMorsy5)
[![Status](https://img.shields.io/badge/Release-Beta-10B981?style=for-the-badge&logo=semver&logoColor=white)](#-quick-start)

<br/>

<h4>
  <a href="#-about-the-project">Overview</a> •
  <a href="#%EF%B8%8F-system-architecture">Architecture</a> •
  <a href="#-core-subsystems">Subsystems</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-quick-start">Quick Start</a>
</h4>

</div>

<a href="#_"><img src="./assets/divider.svg" width="100%" alt="divider"/></a>

## 📌 About The Project

> [!NOTE]
> **White Wolf OS Beta** bridges direct low-level hardware telemetry in **Python** with a sleek **Glassmorphism Web Desktop (`HTML5 / CSS3 / JS`)** using **Eel** — consolidating essential OS utilities without heavy kernel overhead.

**White Wolf OS** هو نموذج أولي لنظام تشغيل خفيف الوزن ومخصص لتبسيط إدارة موارد الجهاز وبيئة العمل. يعتمد النظام على معمارية تربط بين **Python** كمحرك خلفي للتعامل المباشر مع الهاردوير والملفات، وبين واجهة رسومية عصرية بتصميم **Glassmorphism** عبر مكتبة **Eel** لتقديم تجربة استخدام سلسة وسريعة.

<a href="#_"><img src="./assets/divider.svg" width="100%" alt="divider"/></a>

## 🏗️ System Architecture

<div align="center">
  <a href="#_"><img src="./assets/os-architecture.svg" alt="White Wolf OS Architecture" width="100%"/></a>
</div>

<a href="#_"><img src="./assets/divider.svg" width="100%" alt="divider"/></a>

## ✨ Core Subsystems

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📁 File System Manager (Explorer)</h3>
      <p>Full local drive navigation supporting standard <b>CRUD</b> operations (Create, Read, Update, Delete), paired with a fast built-in media player and custom <b>Windows 11-style context menus</b>.</p>
      <p><i>مستكشف ملفات متكامل لإدارة الأقراص والملفات مع مشغل وسائط مدمج وقوائم سياق عصرية.</i></p>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ Process Manager (Task Manager)</h3>
      <p>Live process monitor polling active system tasks in real time, displaying <b>Process Names</b>, <b>PIDs</b>, and per-process <b>Memory consumption</b> metrics.</p>
      <p><i>مدير مهام حي يعرض العمليات النشطة وأرقامها التعريفية (PIDs) ونسب استهلاك الذاكرة لحظيًا.</i></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 Memory Management Engine</h3>
      <p>Real-time RAM telemetry module featuring dynamic progress bars breaking down <b>Total RAM</b>, <b>Used RAM</b>, and <b>Free RAM</b> capacity.</p>
      <p><i>وحدة مراقبة حية للذاكرة العشوائية توضح السعة الكلية والمستخدمة والمتاحة عبر مؤشرات تفاعلية.</i></p>
    </td>
    <td width="50%" valign="top">
      <h3>💻 I/O &amp; Hardware Diagnostics</h3>
      <p>Dynamically queries and displays <b>Computer Node Name</b>, <b>OS Version</b>, <b>CPU Architecture</b>, connected logical drives, and live <b>Battery Status</b>.</p>
      <p><i>قراءة وعرض فوري لبيانات المعالج والنظام والأقراص المتصلة وحالة البطارية.</i></p>
    </td>
  </tr>
</table>

<a href="#_"><img src="./assets/divider.svg" width="100%" alt="divider"/></a>

## 🛠️ Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Backend Engine** | `Python 3.10+` | Hardware polling, file I/O, and system control |
| **Desktop GUI** | `HTML5` • `CSS3` • `JavaScript` | Responsive Glassmorphism desktop interface & custom menus |
| **IPC Bridge** | `Eel` | Bi-directional asynchronous communication between Python & JS |
| **Hardware Telemetry** | `psutil` • `py-cpuinfo` • `wmi` | Live CPU, RAM, process, storage, and Windows WMI metrics |
| **Packaging** | `PyInstaller` (`main.spec`) | Standalone desktop executable build configuration |

<a href="#_"><img src="./assets/divider.svg" width="100%" alt="divider"/></a>

## 🚀 Quick Start

> [!TIP]
> Ensure **Google Chrome** or **Microsoft Edge** is installed on your machine, as **Eel** uses it to render the lightweight desktop window.

### 1. Clone the Repository
```bash
git clone [https://github.com/ZiadMorsy5/White-Wolf-OS-Beta.git](https://github.com/ZiadMorsy5/White-Wolf-OS-Beta.git)
cd White-Wolf-OS-Beta
```

### 2. Install Dependencies
```bash
pip install eel psutil py-cpuinfo wmi
```

### 3. Launch White Wolf OS
```bash
python main.py
```

<br/>

<div align="center">

<a href="#top">
  <img src="https://img.shields.io/badge/%E2%AC%86%EF%B8%8F%20Back%20to%20Top-0F172A?style=for-the-badge&logo=githubactions&logoColor=38BDF8" alt="Back to Top"/>
</a>

<br/><br/>

<a href="#_"><img src="./assets/os-footer.svg" alt="White Wolf OS Footer" width="100%"/></a>

</div>
