<p align="center">
  <img src="Screenshot.png" alt="Running MM Plugin Banner" width="100%">
</p>

<h1 align="center">🏗️ Running MM – AutoCAD Plugin</h1>

<p align="center">
  A Powerful Running Length Calculator for AutoCAD
</p>
# 🏗️ Running MM – Professional AutoCAD Plugin

**A Powerful Running Length Calculator for AutoCAD**

Running MM is a professional AutoCAD plugin designed to calculate running lengths, perimeters, and quantities of selected drawing objects quickly and accurately.

Featuring a modern Dark Navy & Gold interface, multi-unit calculations, layer filtering, clipboard integration, CSV export, and drawing annotations, Running MM makes measurement workflows faster, easier, and more efficient.

---

## ✨ Key Features

### 📐 Smart Running Length Calculation
- Calculate total running length of selected drawing objects.
- Supports LINE, LWPOLYLINE, POLYLINE, ARC, SPLINE, and ELLIPSE.
- Calculates CIRCLE circumference automatically using 2 × π × Radius.
- Supports pre-selected objects.
- Choose between selected objects and the entire drawing.

### 📊 Detailed Measurement Reports
- Category-wise measurement breakdown.
- Object count for each category.
- Individual and total running lengths.
- Measurement share percentage.
- Automatic Grand Total calculation.

### 📏 Multiple Measurement Units
View calculated results in:
- Millimeters (mm)
- Meters (m)
- Feet & Inches

### 🎯 Smart Layer Filtering
- Automatically detects layers in the current drawing.
- Filter measurements by specific layers.
- Quickly calculate quantities from selected drawing categories.

### 📋 Productivity Tools
- Automatically copy Grand Total in millimeters.
- Automatically copy hole-related results where applicable.
- One-click copy of the complete measurement report.
- Export measurement reports to CSV.
- Insert measurement summary notes directly into the drawing.

### 🎨 Professional User Interface
- Modern Dark Navy & Gold theme.
- Clean and intuitive interface.
- Easy-to-use measurement controls.
- Built-in fallback interface for environments where the primary UI is unavailable.

### 🖥️ Command-Line Support
Use the plugin through its graphical interface or classic AutoCAD command-line mode.

---

## 🚀 Installation Guide

**Step 1 – Download**

Visit the official releases page:

[Download Running MM – Latest Release](https://github.com/feelsoof123/Running_mm_Plugin/releases)

Download the available plugin release assets.

**Step 2 – Load into AutoCAD**

1. Open AutoCAD.
2. Type `APPLOAD` in the command line.
3. Press Enter.
4. Browse to the downloaded `running_mm.lsp` file.
5. Select the file and click Load.

**Step 3 – Start Using**

After successfully loading the plugin, enter:

`RUNNINGMM`

Press Enter to launch the main calculator.

---

## ⌨️ Available Commands

| Command | Description |
|---|---|
| `RUNNINGMM` | Launch the main calculator |
| `RMM` | Short command alias |
| `-RUNNINGMM` | Classic command-line mode |
| `-RMM` | Short alias for command-line mode |

---

## 📖 How to Use

1. Open your AutoCAD drawing.
2. Load the Running MM plugin.
3. Select the objects you want to measure, or choose the appropriate drawing scope.
4. Apply a layer filter if required.
5. Run the calculation.
6. Review the category-wise measurement breakdown.
7. Copy your results, export a CSV report, or insert a summary into your drawing.

---

## ⚙️ Technical Information

| Property | Details |
|---|---|
| Project | Running MM |
| Application | AutoCAD |
| Plugin Format | AutoLISP (.lsp) |
| User Interface | Windows Presentation Foundation (WPF) |
| UI Technology | PowerShell + XAML |
| Release | v1.0 |
| Platform | Windows |

The plugin uses AutoLISP, Visual LISP/ActiveX, and an embedded PowerShell-based WPF interface.

---

## 📦 Latest Release

**Running MM AutoCAD Plugin v1.0**

The first official release of Running MM.

👉 [View All Releases](https://github.com/feelsoof123/Running_mm_Plugin/releases)

---

## 👨‍💻 Developer

**Shaiekh Fielsouf Ansari**

Developed with a focus on accuracy, productivity, and simplifying everyday AutoCAD measurement workflows.

---

## ⭐ Support the Project

If Running MM helps improve your workflow:

- Give the repository a ⭐ Star.
- Share it with other AutoCAD professionals.
- Report bugs or suggest improvements through GitHub Issues.

**GitHub Repository:**  
https://github.com/feelsoof123/Running_mm_Plugin

---

*Running MM – Measure Smarter. Work Faster. Design Better.*
