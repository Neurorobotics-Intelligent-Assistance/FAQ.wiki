
# Frequently Asked Questions

Welcome to the LAB FAQ wiki!

Please update the following pages with your issues and solutions when possible. This has the potential to save you and your colleagues lots of wasted time!

---

## 📌 Standard Rules for Contributions

To keep documentation tidy, unified, and easy to read:

1. **One Page per Device / Category:** Do not mix devices. Create a separate page for each new sensor, motor controller, board, or standalone software tool (e.g., `IMU-Sensors`, `Motor-Controllers`, `Git-Issues`).
2. **Mandatory Dropdown Format:** Every single troubleshooting entry must use the `<details>` dropdown format.
3. **Hyperlink the Source:** In the `<summary>` title, provide a link to the external forum, vendor documentation, or relevant GitHub issue whenever possible.

---

## 📋 Copy-Paste Template for New Issues

When adding a resolved issue to any page, copy and paste this exact snippet:

```html
<details>
<summary><a href="LINK_TO_SOURCE_OR_#" target="_blank">Short Issue Title / Error Name</a></summary>

**Environment:** (e.g., Ubuntu 22.04, Python 3.10, MATLAB R2023b, Firmware v1.2)

**Symptom / Error Log:**
```text

Paste error traceback, terminal messages, or sensor symptoms here