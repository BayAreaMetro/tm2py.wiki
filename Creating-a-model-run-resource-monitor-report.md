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
  - **`\Processor(_Total)\% Processor Time`** - % Processor Time is the percentage of elapsed time that the processor spends to execute a non-Idle thread. It is calculated by measuring the percentage of time that the processor spends executing the idle thread and then subtracting that value from 100%. (Each processor has an idle thread that consumes cycles when no other threads are ready to run). This counter is the primary indicator of processor activity, and displays the average percentage of busy time observed during the sample interval. It should be noted that the accounting calculation of whether the processor is idle is performed at an internal sampling interval of the system clock (10ms). On todays fast processors, % Processor Time can therefore underestimate the processor utilization as the processor may be spending a lot of time servicing threads between the system clock sampling interval. Workload based timer applications are one example  of applications  which are more likely to be measured inaccurately as timers are signaled just after the sample is taken.
  - **`\Processor(_Total)\% Privileged Time`** - % Privileged Time is the percentage of elapsed time that the process threads spent executing code in privileged mode.  When a Windows system service in called, the service will often run in privileged mode to gain access to system-private data. Such data is protected from access by threads executing in user mode. Calls to the system can be explicit or implicit, such as page faults or interrupts. Unlike some early operating systems, Windows uses process boundaries for subsystem protection in addition to the traditional protection of user and privileged modes. Some work done by Windows on behalf of the application might appear in other subsystem processes in addition to the privileged time in the process.
  - **`\Processor(_Total)\% DPC Time`** - % DPC Time is the percentage of time that the processor spent receiving and servicing deferred procedure calls (DPCs) during the sample interval. DPCs are interrupts that run at a lower priority than standard interrupts. % DPC Time is a component of % Privileged Time because DPCs are executed in privileged mode. They are counted separately and are not a component of the interrupt counters. This counter displays the average busy time as a percentage of the sample time.
  - **`\Processor(_Total)\% Interrupt Time`** - % Interrupt Time is the time the processor spends receiving and servicing hardware interrupts during sample intervals. This value is an indirect indicator of the activity of devices that generate interrupts, such as the system clock, the mouse, disk drivers, data communication lines, network interface cards and other peripheral devices. These devices normally interrupt the processor when they have completed a task or require attention. Normal thread execution is suspended during interrupts. Most system clocks interrupt the processor every 10 milliseconds, creating a background of interrupt activity. suspends normal thread execution during interrupts. This counter displays the average busy time as a percentage of the sample time.

- **System**
  - **`\System\Processor Queue Length`** - Processor Queue Length is the number of threads in the processor queue.  Unlike the disk counters, this counter counters, this counter shows ready threads only, not threads that are running.  There is a single queue for processor time even on computers with multiple processors. Therefore, if a computer has multiple processors, you need to divide this value by the number of processors servicing the workload. A sustained processor queue of less than 10 threads per processor is normally acceptable, dependent of the workload.
  - **`\System\Context Switches/sec`** - Context Switches/sec is the combined rate at which all processors on the computer are switched from one thread to another.  Context switches occur when a running thread voluntarily relinquishes the processor, is preempted by a higher priority ready thread, or switches between user-mode and privileged (kernel) mode to use an Executive or subsystem service.  It is the sum of Thread\\Context Switches/sec for all threads running on all processors in the computer and is measured in numbers of switches.  There are context switch counters on the System and Thread objects. This counter displays the difference between the values observed in the last two samples, divided by the duration of the sample interval.

- **Memory**
  - **`\Memory\Committed Bytes`** - Committed Bytes is the amount of committed virtual memory, in bytes. Committed memory is the physical memory which has space reserved on the disk paging file(s). There can be one or more paging files on each physical drive. This counter displays the last observed value only; it is not an average.
  - **`\Memory\% Committed Bytes In Use`** - % Committed Bytes In Use is the ratio of Memory\\Committed Bytes to the Memory\\Commit Limit. Committed memory is the physical memory in use for which space has been reserved in the paging file should it need to be written to disk. The commit limit is determined by the size of the paging file.  If the paging file is enlarged, the commit limit increases, and the ratio is reduced). This counter displays the current percentage value only; it is not an average.
  - **`\Memory\Available MBytes`** - Available MBytes is the amount of physical memory, in Megabytes, immediately available for allocation to a process or for system use. It is equal to the sum of memory assigned to the standby (cached), free and zero page lists.
  - **`\Memory\Pages/sec`** - Pages/sec is the rate at which pages are read from or written to disk to resolve hard page faults. This counter is a primary indicator of the kinds of faults that cause system-wide delays.  It is the sum of Memory\\Pages Input/sec and Memory\\Pages Output/sec.  It is counted in numbers of pages, so it can be compared to other counts of pages, such as Memory\\Page Faults/sec, without conversion. It includes pages retrieved to satisfy faults in the file system cache (usually requested by applications) non-cached mapped memory files.

- **Physical Disk (Total)**
  - **`\PhysicalDisk(_Total)\% Disk Time`** - % Disk Time is the percentage of elapsed time that the selected disk drive was busy servicing read or write requests.
  - **`\PhysicalDisk(_Total)\Avg. Disk sec/Read`** - Avg. Disk sec/Read is the average time, in seconds, of a read of data from the disk.
  - **`\PhysicalDisk(_Total)\Avg. Disk sec/Write`** - Avg. Disk sec/Write is the average time, in seconds, of a write of data to the disk.
  - **`\PhysicalDisk(_Total)\Current Disk Queue Length`** - Current Disk Queue Length is the number of requests outstanding on the disk at the time the performance data is collected. It also includes requests in service at the time of the collection. This is a instantaneous snapshot, not an average over the time interval. Multi-spindle disk devices can have multiple requests that are active at one time, but other concurrent requests are awaiting service. This counter might reflect a transitory high or low queue length, but if there is a sustained load on the disk drive, it is likely that this will be consistently high. Requests experience delays proportional to the length of this queue minus the number of spindles on the disks. For good performance, this difference should average less than two.

- **Network (specified interface or all via wildcard)**
  - **`\Network Interface($NetworkInterfaceName)\Bytes Total/sec`** - Bytes Total/sec is the rate at which bytes are sent and received over each network adapter, including framing characters. Network Interface\Bytes Total/sec is a sum of Network Interface\Bytes Received/sec and Network Interface\Bytes Sent/sec.

lmz: I chose to save to `E:\Model3C-Share\PerfMon`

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
