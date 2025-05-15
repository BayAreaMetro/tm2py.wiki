# Model run Monitoring with Windows Performance Monitor

This guide shows you how to collect a model run's worth of CPU, memory, disk, and network metrics using Windows Performance Monitor (PerfMon) and export a shareable report.

---

## 1. Create a Data Collector Set

1. Press **Win + R**, type `perfmon`, and press **Enter**.  
2. In the left pane, expand **Data Collector Sets → User Defined**.  
3. Right-click **User Defined** → **New → Data Collector Set**.  
4. Name it, e.g. `4-Day System Monitor`, choose **Create manually (Advanced)**, click **Next**.  
5. Check **Performance counter**, click **Next**.

---

## 2. Add Performance Counters

1. Click **Add…** and choose the counters you need:  
   - **Processor → % Processor Time → \_Total** (or per-core instances)  
   - **Memory → Available MBytes**  
   - **PhysicalDisk → Disk Read Bytes/sec**, **Disk Write Bytes/sec**, optionally **% Disk Time**  
   - **Network Interface → Bytes Total/sec** (select your active adapter)  
2. Set **Sample interval** (e.g. `15 seconds` or `60 seconds`), click **OK → Next**.

---

## 3. Configure Log Settings

1. Choose **Log format**:  
   - **CSV** for easy Excel import  
   - **Binary (.blg)** for deeper analysis with PAL, Relog, etc.  
2. Select a **root directory**, e.g. `C:\PerfLogs\4DayMonitor`, click **Next → Finish**.

---

## 4. Schedule Auto-Start & Auto-Stop

1. Under **User Defined**, find your new set, right-click → **Properties**.  
2. On the **Schedule** tab, click **Add…** → set **Start date/time** (e.g. today at 9 AM).  
3. On the **Stop Condition** tab, check **Overall duration**, enter **4 days**.  
4. Click **OK**.

> Now PerfMon will start at your scheduled time and stop automatically after four days.

---

## 5. Start Collection

- **Manual Start:** Right-click your collector set → **Start**.  
- **Scheduled Start:** Let the schedule trigger it at your configured time.

---

## 6. View & Export the Report

1. After the 4-day collection finishes, open **Performance Monitor**.  
2. In the left pane, expand **Reports → User Defined → 4-Day System Monitor → Latest**.  
3. Select **Report** to see time-series charts and tables.

### Export Options

- **HTML/MHT**: Click the menu (☰) → **Save As…** → choose `.htm` or `.mht`.  
- **Copy to Office**: Select the table/chart, press **Ctrl +C**, paste into Word/Excel.  
- **Print to PDF**: **File → Print** → choose **Microsoft Print to PDF**.

---

## Optional: Command-Line Collection with `logman`

You can script everything via PowerShell or Command Prompt:

```powershell
# 1. Create the counter set
logman create counter "4DayLog" `
  -o "C:\PerfLogs\4DayLog" `
  -f csv `
  -si 60 `
  -c "\Processor(_Total)\% Processor Time" `
     "\Memory\Available MBytes" `
     "\PhysicalDisk(_Total)\Disk Read Bytes/sec" `
     "\PhysicalDisk(_Total)\Disk Write Bytes/sec" `
     "\Network Interface(*)\Bytes Total/sec"

# 2. Start collection
logman start "4DayLog"

# ...wait 4 days...

# 3. Stop collection
logman stop "4DayLog"