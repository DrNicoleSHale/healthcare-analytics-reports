# Healthcare Analytics Report Generator

## 📋 Overview

**Business Problem:** Analysts struggle to communicate technical findings to executives. Raw output doesn't tell a compelling story.

**Solution:** Reusable HTML/CSS templates for executive summaries with color-coded indicators and actionable recommendations.

**Impact:** Reduced report creation from **2+ hours to 15-20 minutes**.

---

## 🛠️ Technologies

- HTML5, CSS3
- No JavaScript dependencies (works everywhere, even in email)

---

## 📊 Template Types

1. **Executive Summary** - Full report with metrics, findings, and action items
2. **Comparison Dashboard** - Side-by-side analysis across offices/regions
3. **Priority List** - Ranked recommendations with severity indicators
4. **Quick Summary** - Single-page overview for busy stakeholders

---

## 🎨 Design System

| Purpose | Color | Hex | Class |
|---------|-------|-----|-------|
| Success/Good | Green | `#2ecc71` | `.good` |
| Warning/Caution | Orange | `#f39c12` | `.warning` |
| Critical/Bad | Red | `#e74c3c` | `.bad` |

### Status Indicators
```html
<span class="good">✓ 95.2%</span>     <!-- Green: Meeting target -->
<span class="warning">⚠ 72.1%</span>  <!-- Orange: Needs attention -->
<span class="bad">✗ 43.5%</span>      <!-- Red: Critical issue -->
```

---

## 💡 Design Philosophy

1. **Scannable** - Executives skim; use color and icons to guide attention
2. **Actionable** - Every report ends with clear next steps
3. **Self-contained** - Single HTML file, no external dependencies
4. **Print-friendly** - Looks good on screen and on paper

---

## 📁 Files

| File | Description |
|------|-------------|
| `examples/data_completeness.html` | Real executive summary example |

---

## 🚀 Usage

1. Copy the template HTML file
2. Replace placeholder data with your metrics
3. Update findings and recommendations
4. Open in browser or share as file

No build process, no dependencies - just edit and go!
