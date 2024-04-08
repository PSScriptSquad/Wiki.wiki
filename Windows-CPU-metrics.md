Like most things measuring CPU utilization appears to be straightforward and it used to be that way. Processors are rated in GHz which “is a frequency unit that measures the number of cycles per second”, so a 2.0 GHz processor can do 2 billion cycles worth of work per second. If the CPU is doing only 1 billion cycles per second then it is 50% utilized. Seems easy enough.

However, processors today have multiple cores that dynamically change their frequency to boost performance (Turbo Boost) or save power (C-states), hyperthreading where more than one thread can be executed at one time on a single core, thermal throttling, and other technologies that make the number of cycles available per second dynamic. Due to this complexity, measuring CPU usage is actually hard.

Process Explorer (developed by Microsoft), and other monitoring tools such as HWiNFO, PRTG’s native CPU sensor, Zabbix, Nagios, and Hetrixtools all use a derivative of “Processor Time” to measure CPU utilization. Processor Time’s definition is very close to my explanation above, but specifically defined as, “Processor Time is calculated by measuring the percentage of time that the processor spends executing the idle thread and then subtracting that value from 100%.” According to Microsoft, “Processor Time is the primary indicator of processor activity, and displays the average percentage of busy time observed during the sample interval.”

Due to the dynamic nature of CPUs today, Microsoft changed the CPU utilization graph on the performance tab of Task Manager starting with Windows 8. Instead of measuring the percentage of time that the processor is busy, it measures the actual work that the processor performs. This is called Processor Utility. “Processor Utility is defined as the amount of work a processor is completing, as a percentage of the amount of work the processor could complete if it were running at its nominal performance and never idle.” Measuring the actual work takes the Turbo Boost, and performance state into account. Taking these factors into account seems like a great idea, but it has a downside.

The maximum work a processor can perform is indeterminate because it is dynamic, so Microsoft bases the upper limit on its nominal performance. Because of this, Turbo Boost and the other technologies mentioned above can drive the processor above 100% utilization. This was counterintuitive to users since most people expect 100% to be the upper limit, so Microsoft only displays up to 100% and any value higher is capped at 100%. This distorts its intended representation of CPU utilization, and makes it ambiguous.

Since Task manager is the built-in “go to” source of CPU utilization truth, it's typically blindly trusted and when some other tool disagrees we think that tool is incorrect. I think there are multiple ways of measuring CPU utilization and the intention of the Processor Utility approach was good, but that does not discredit Processor Time. Ultimately the goal is to identify when a server is overloaded and take action to get it down to a desirable state as quickly as possible. Identifying thresholds corresponding to that goal regardless of approach should satisfy the requirement along with ensuring the sample size and frequency of request will match the SLA.

I run this ScriptBlock via Invoke-Command once per minute. I manipulate the data further locally to be ingested into PRTG.

```
$SB = {  
    (Get-Counter '\Processor Information(*)\% Processor Utility' -SampleInterval 1 -MaxSamples 20).CounterSamples |
        Select InstanceName, CookedValue |
    Group-Object -Property InstanceName | % {
        $Stats = $_.Group | Measure-Object -Property CookedValue -Average -Maximum
        [PSCustomObject]@{
            'Timestamp' = (Get-Date).ToString("yyyy-MM-dd HH:mm:ss.ms")
            'Name' = $_.name
            'Average' = [math]::round(($Stats).Average,2)
            'Maximum' = [math]::round(($Stats).Maximum,2)
        }
    }
}
```
