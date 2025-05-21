# Model Run Monitoring with Windows Performance Monitor (Phased Testing)


---

## Create a Data Collector Set

1. Press **Win + R**, type `perfmon`, and press **Enter**.  
2. In the left pane, expand **Data Collector Sets → User Defined**.  
3. Right-click **User Defined** → **New → Data Collector Set**.  
4. Name it (e.g. `TravelModelMonitor`), choose **Create manually (Advanced)**, click **Next**.  
5. Check **Performance counter**, click **Next**.

---

 ##  Performance Counters
- **Processor(_Total)**
  - `\Processor(_Total)\% Processor Time`
  - `\Processor(_Total)\% Privileged Time`
  - `\Processor(_Total)\% DPC Time`
  - `\Processor(_Total)\% Interrupt Time`

- **System**
  - `\System\Processor Queue Length`
  - `\System\Context Switches/sec`

- **Memory**
  - `\Memory\% Committed Bytes In Use`
  - `\Memory\Available MBytes`
  - `\Memory\Pages/sec`

- **Disk (Total)**
  - `\PhysicalDisk(_Total)\% Disk Time`
  - `\PhysicalDisk(_Total)\Avg. Disk sec/Read`
  - `\PhysicalDisk(_Total)\Avg. Disk sec/Write`
  - `\PhysicalDisk(_Total)\Current Disk Queue Length`

- **Network (specified interface or all via wildcard)**
  - `\Network Interface($NetworkInterfaceName)\Bytes Total/sec`


### Capture & Analyze  
1. **Start** the collector.  
2. Run the full model or targeted repro.  
3. Stop and open the `.etl` in Windows Performance Analyzer to correlate events with your PerfMon CSV/BLG.

---

## Optional Schedule Auto-Start & Auto-Stop

1. In **Data Collector Sets → User Defined**, right-click your set → **Properties**.  
2. On **Schedule**, click **Add…** → set **Start date/time**.  
3. On **Stop Condition**, check **Overall duration** → enter run length (e.g. `4 days`).  
4. Click **OK**.

---

##  View & Export the Report

1. After collection, open **Performance Monitor** → **Reports → User Defined → TravelModelMonitor → Latest**.  
2. For CSV runs, open directly in Excel or pandas; for BLG, convert via:

   ```powershell
   relog "C:\PerfLogs\TravelModelMonitor\TravelModelMonitor.blg" -f CSV -o "...\TravelModelMonitor.csv"
