# Model Run Monitoring with Windows Performance Monitor

This guide shows you how to collect a full model run’s worth of CPU, memory, disk, and network metrics (plus kernel, paging, and process-level diagnostics) using Windows Performance Monitor (PerfMon) and export a shareable report.

---

## 1. Create a Data Collector Set

1. Press **Win + R**, type `perfmon`, and press **Enter**.  
2. In the left pane, expand **Data Collector Sets → User Defined**.  
3. Right-click **User Defined** → **New → Data Collector Set**.  
4. Name it (e.g. `TravelModelMonitor`), choose **Create manually (Advanced)**, click **Next**.  
5. Check **Performance counter**, click **Next**.

---

## 2. Add Performance Counters

1. Click **Add…** and select the following counters:

   **CPU & Kernel**  
   - Processor → % DPC Time → _Total  
   - Processor → % Interrupt Time → _Total  
   - Processor → % Processor Time → _Total  
   - Processor → % Privileged Time → _Total  
   - System → Context Switches/sec  
   - System → Processor Queue Length  

   **Memory & Paging**  
   - Memory → Available MBytes  
   - Memory → Page Faults/sec  
   - Memory → Pages/sec  
   - Paging File → % Usage → _Total  

   **Disk I/O**  
   - LogicalDisk → Avg. Disk Queue Length → _Total  
   - LogicalDisk → Current Disk Queue Length → _Total  
   - PhysicalDisk → % Disk Time → _Total  
   - PhysicalDisk → Avg. Disk sec/Transfer → _Total  
   - PhysicalDisk → Disk Read Bytes/sec → _Total  
   - PhysicalDisk → Disk Write Bytes/sec → _Total  

   **Network**  
   - Network Interface → Bytes Total/sec → *(your adapter)*  
   - Network Interface → Output Queue Length → *(your adapter)*  
   - Network Interface → Packets Outbound Errors → *(your adapter)*  
   - Network Interface → Packets Received Errors → *(your adapter)*  

   **Process-Level (e.g. `python.exe`)**  
   - Process → % Processor Time → python  
   - Process → Handle Count → python  
   - Process → IO Data Bytes/sec → python  
   - Process → Private Bytes → python  
   - Process → Thread Count → python  
   - Process → Working Set → python  

   **Safety Nets**  
   - LogicalDisk → % Free Space → (drive)  
   - System → System Calls/sec  

2. **Trace Data (ETW Providers)**  
   Switch to the **Trace Data** tab and click **Add…**, then pick these providers:

   - Microsoft-Windows-Kernel-Context  
   - Microsoft-Windows-Kernel-DPC  
   - Microsoft-Windows-Kernel-Disk  
   - Microsoft-Windows-Kernel-File  
   - Microsoft-Windows-Kernel-Interrupt  
   - Microsoft-Windows-Kernel-Memory  
   - Microsoft-Windows-Kernel-Network  
   - Microsoft-Windows-Kernel-Power  
   - Microsoft-Windows-Kernel-Process  
   - Microsoft-Windows-Kernel-Thread  

   *(Optionally add user-mode providers like `Microsoft-Windows-WinINet`, `Microsoft-Windows-WindowsHTTPAPI`, or the `Python` ETW provider.)*  

3. Set your **Sample interval** to 30 seconds, click **OK → Next** to continue.  

---

## 3. Configure Log Settings

1. Choose **Log format**:  
   - **CSV** for Excel-friendly output  
   - **Binary (.blg)** for PAL/Relog analysis  
2. Select a **root directory**, e.g. `C:\PerfLogs\TravelModelMonitor`, click **Next → Finish**.

---

## 4. Schedule Auto-Start & Auto-Stop

1. Under **User Defined**, find your collector set, right-click → **Properties**.  
2. On the **Schedule** tab, click **Add…** → set **Start date/time** (e.g. today at 9 AM).  
3. On the **Stop Condition** tab, check **Overall duration**, enter your model run length (e.g. `4 days`).  
4. Click **OK**.

> PerfMon will now start at the scheduled time and stop automatically after the configured duration.

---

## 5. Start Collection

- **Manual Start:** Right-click your collector set → **Start**.  
- **Scheduled Start:** Let the schedule trigger it.

---

## 6. View & Export the Report

1. After collection completes, open **Performance Monitor**.  
2. In the left pane, expand **Reports → User Defined → TravelModelMonitor → Latest**.  
3. Select **Report** to view charts and tables.

### Export Options

- **HTML/MHT**: Click ☰ → **Save As…** → choose `.htm` or `.mht`.  
- **Copy to Office**: Select a chart/table, press **Ctrl + C**, paste into Word/Excel.  
- **Print to PDF**: **File → Print** → choose **Microsoft Print to PDF**.

---



## 7. Verifying Your Data Collector Set

Once you’ve started your collector, use these checks to confirm it’s capturing exactly what you expect:

1. **Check “Status” in PerfMon**  
   - In the left pane, expand **Data Collector Sets → User Defined**.  
   - Find your set (e.g. `TravelModelMonitor`), and make sure its icon shows a green ▶️ (running).  
   - Right-click → **Status** to see “Running” with start time and sample interval countdown.

2. **View Live Data in the Performance Monitor Pane**  
   - Click **Performance Monitor** in the left tree.  
   - Click the green ➕ toolbar button and add a few of your key counters (e.g. `% Processor Time`, `Available MBytes`, `Disk Read Bytes/sec`).  
   - Verify you see real-time traces advancing. If they’re locked at zero or flat, your set may not include the right instance or your sample interval is too long.

3. **Inspect the Output Folder**  
   - Navigate to your log directory (e.g. `C:\PerfLogs\TravelModelMonitor`).  
   - Confirm a `.blg` or `.csv` file is being created and its size is growing over time.  
   - Open the latest CSV in a text editor or Excel—ensure you see timestamp rows and your chosen counter columns.



## Optional: Command-Line Collection with `logman`

Script everything in PowerShell or CMD:

```powershell
# 1. Create the counter set
logman create counter "TravelModelLog" `
  -o "C:\PerfLogs\TravelModelLog" `
  -f csv `
  -si 60 `
  -c "\Processor(_Total)\% Processor Time" `
     "\Processor(_Total)\% Privileged Time" `
     "\System\Processor Queue Length" `
     "\Processor(_Total)\% DPC Time" `
     "\Processor(_Total)\% Interrupt Time" `
     "\System\Context Switches/sec" `
     "\Memory\Available MBytes" `
     "\Memory\Page Faults/sec" `
     "\Memory\Pages/sec" `
     "\Paging File(_Total)\% Usage" `
     "\PhysicalDisk(_Total)\Disk Read Bytes/sec" `
     "\PhysicalDisk(_Total)\Disk Write Bytes/sec" `
     "\LogicalDisk(_Total)\Current Disk Queue Length" `
     "\LogicalDisk(_Total)\Avg. Disk Queue Length" `
     "\PhysicalDisk(_Total)\% Disk Time" `
     "\PhysicalDisk(_Total)\Avg. Disk sec/Transfer" `
     "\Network Interface(*)\Bytes Total/sec" `
     "\Network Interface(*)\Output Queue Length" `
     "\Network Interface(*)\Packets Outbound Errors" `
     "\Network Interface(*)\Packets Received Errors" `
     "\Process(python)\% Processor Time" `
     "\Process(python)\Private Bytes" `
     "\Process(python)\Working Set" `
     "\Process(python)\Thread Count" `
     "\Process(python)\Handle Count" `
     "\Process(python)\IO Data Bytes/sec" `
     "\LogicalDisk(C:)\% Free Space" `
     "\System\System Calls/sec"

# 2. Start collection
logman start "TravelModelLog"

# ...wait for your model run...

# 3. Stop collection
logman stop "TravelModelLog"

4. **Use `logman` to Query Running Sets**  
   ```powershell
   logman query
