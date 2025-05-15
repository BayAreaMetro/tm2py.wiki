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

 Baseline Performance Counters

- **Processor(_Total) → % Processor Time** :contentReference[oaicite:0]{index=0}  
- **System → Processor Queue Length** :contentReference[oaicite:1]{index=1}  
- **System → Context Switches/sec** :contentReference[oaicite:2]{index=2}  
- **Memory → Available MBytes** :contentReference[oaicite:3]{index=3}  
- **Memory → Pages/sec** :contentReference[oaicite:4]{index=4}  
- **Paging File(_Total) → % Usage** :contentReference[oaicite:5]{index=5}  
- **PhysicalDisk(_Total) → Avg. Disk sec/Read** :contentReference[oaicite:6]{index=6}  
- **PhysicalDisk(_Total) → Avg. Disk sec/Write** :contentReference[oaicite:7]{index=7}  
- **PhysicalDisk(_Total) → Current Disk Queue Length** :contentReference[oaicite:8]{index=8}  
- **Network Interface(*) → Bytes Total/sec** :contentReference[oaicite:9]{index=9}  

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
