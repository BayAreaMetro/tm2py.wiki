# Model Run Monitoring with Windows Performance Monitor (Phased Testing)

This guide walks you through a three-phase approach—start lean, then expand—to collect CPU, memory, disk, network, and trace-level metrics for your travel model runs. Adjust intervals and duration as needed.

---

## 1. Create a Data Collector Set

1. Press **Win + R**, type `perfmon`, and press **Enter**.  
2. In the left pane, expand **Data Collector Sets → User Defined**.  
3. Right-click **User Defined** → **New → Data Collector Set**.  
4. Name it (e.g. `TravelModelMonitor`), choose **Create manually (Advanced)**, click **Next**.  
5. Check **Performance counter**, click **Next**.

---

## 2. Phase 1: Pilot Core Metrics

### 2.1 Add Phase 1 Counters  
Click **Add…** and select these six “must-have” counters:

- **Memory → Available MBytes**  
- **Network Interface → Bytes Total/sec** *(your adapter)*  
- **PhysicalDisk → Disk Read Bytes/sec → _Total**  
- **PhysicalDisk → Disk Write Bytes/sec → _Total**  
- **Process → % Processor Time → python**  
- **Processor → % Processor Time → _Total**  

### 2.2 Configure Log Settings  
1. Click **Next**.  
2. Under **Log format**, choose **Comma Separated (CSV)** (or **Binary (.blg)** if you prefer).  
3. Set **Root directory** (e.g. `C:\PerfLogs\TravelModelMonitor`), click **Next → Finish**.  

### 2.3 Run & Verify  
1. Right-click **TravelModelMonitor** → **Start**.  
2. Let it run 5–10 minutes.  
3. Stop the set, then open **Reports → User Defined → TravelModelMonitor → Latest**.  
4. Confirm the six core charts show expected variation.

---

## 3. Phase 2: Add Additional Diagnostics

### 3.1 Add Phase 2 Counters  
Right-click **TravelModelMonitor** → **Properties** → **Performance Counters** → **Add…**, then:

- **LogicalDisk → Current Disk Queue Length → _Total**  
- **Memory → Page Faults/sec**  
- **Network Interface → Packets Outbound Errors** *(your adapter)*  
- **System → Context Switches/sec**  
- **System → Processor Queue Length**  

### 3.2 Restart & Verify  
1. Apply changes and **Start** the collector again.  
2. Run for another short span (10–15 minutes).  
3. Check your report for disk queuing, paging, thread contention, and queuing signals.

---

## 4. Phase 3: ETW Trace Providers

### 4.1 Add Kernel-Mode Providers  
In **Properties → Trace Data → Add…**, enable:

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

*(Optionally add user-mode providers: `Microsoft-Windows-WinINet`, `Microsoft-Windows-WindowsHTTPAPI`, or `Python`.)*

### 4.2 Capture & Analyze  
1. **Start** the collector.  
2. Run the full model or targeted repro.  
3. Stop and open the `.etl` in Windows Performance Analyzer to correlate events with your PerfMon CSV/BLG.

---

## 5. Schedule Auto-Start & Auto-Stop

1. In **Data Collector Sets → User Defined**, right-click your set → **Properties**.  
2. On **Schedule**, click **Add…** → set **Start date/time**.  
3. On **Stop Condition**, check **Overall duration** → enter run length (e.g. `4 days`).  
4. Click **OK**.

---

## 6. View & Export the Report

1. After collection, open **Performance Monitor** → **Reports → User Defined → TravelModelMonitor → Latest**.  
2. For CSV runs, open directly in Excel or pandas; for BLG, convert via:

   ```powershell
   relog "C:\PerfLogs\TravelModelMonitor\TravelModelMonitor.blg" -f CSV -o "...\TravelModelMonitor.csv"
