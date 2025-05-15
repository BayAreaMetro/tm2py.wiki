1. Create a Data Collector Set
1.	Press ⊞ Win, type perfmon, and hit Enter to launch Performance Monitor.
2.	In the left tree, expand Data Collector Sets → User Defined.
3.	Right-click User Defined → New → Data Collector Set.
4.	Give it a name (e.g. 4-Day System Monitor), select Create manually (Advanced), and click Next.
5.	Check Performance counter, click Next.
2. Add the Counters
1.	Click Add… and pick the counters you care about:
o	Processor → % Processor Time → select _<all instances>_ (or individual cores)
o	Memory → Available MBytes
o	PhysicalDisk → Disk Read Bytes/sec, Disk Write Bytes/sec, optionally % Disk Time
o	Network Interface → Bytes Total/sec (select your active adapter)
2.	Set the Sample interval (e.g. 15 seconds or 60 seconds) depending on granularity vs. file size—then click OK → Next.
3. Configure Log Settings
1.	Choose a log format:
o	CSV if you want immediately shareable tables in Excel
o	Binary (.blg) if you later plan to use tools like PAL or Relog for deeper analysis
2.	Pick a root directory (e.g. C:\PerfLogs\4DayMonitor) → Next → Finish.
4. Schedule Auto-Start & Auto-Stop
1.	Under User Defined, find your new set, right-click → Properties.
2.	Go to the Schedule tab → Add… → set the start date/time (today at 9 AM, for example).
3.	Go to the Stop Condition tab → check Overall duration and set it to 4 days.
4.	Click OK.
Now PerfMon will start collecting at your scheduled time and automatically stop after 4 days.
5. Start (Manually or Wait)
•	To kick it off immediately, right-click your collector set → Start.
•	Otherwise let the scheduler start it at your configured time.
6. Viewing & Exporting the Report
1.	Once the 4-day run finishes, switch back to PerfMon.
2.	Expand Reports → User Defined → 4-Day System Monitor → Latest.
3.	Click the Report node to see charts and tables of every counter.
To share this report:
•	Export to HTML: In the chart pane, go to the menu (hamburger icon) → Save As… → choose .htm or .mht.
•	Copy to Word/Excel: Select the table, copy (Ctrl +C), and paste into your document.
•	Print to PDF: File → Print → choose “Microsoft Print to PDF.”
