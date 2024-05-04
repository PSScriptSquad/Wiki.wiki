At first glance, measuring CPU utilization seems straightforward. Processors are rated in GHz, which indicates the number of cycles per second they can perform. For instance, a 2.0 GHz processor can handle 2 billion cycles per second. If it's only doing 1 billion cycles per second, it's 50% utilized. Seems simple, right?

However, modern processors are more complex. They have multiple cores, dynamic frequency changes for performance boost (Turbo Boost) or power saving (C-states), hyperthreading allowing multiple threads to run on one core, thermal throttling, and other technologies, making the available cycles per second dynamic. This complexity makes measuring CPU usage challenging.

Process Explorer (developed by Microsoft), and other monitoring tools such as HWiNFO, PRTG’s native CPU sensor, Zabbix, Nagios, and Hetrixtools all use a derivative of “Processor Time” to measure CPU utilization. Processor Time’s definition is very close to my explanation above, but specifically defined as, “Processor Time is calculated by measuring the percentage of time that the processor spends executing the idle thread and then subtracting that value from 100%.” According to Microsoft, “Processor Time is the primary indicator of processor activity, and displays the average percentage of busy time observed during the sample interval.”

However, with the dynamic nature of modern CPUs, Microsoft changed the CPU utilization graph in Task Manager starting with Windows 8. Instead of measuring the percentage of time the processor is busy, it measures the actual work the processor performs, termed "Processor Utility". It calculated as the amount of work a processor is completing, as a percentage of the amount of work the processor could complete if it were running at its nominal performance and never idle.” 

This approach accounts for Turbo Boost and performance states, but it has a downside. The maximum work a processor can perform is uncertain because it changes dynamically. Microsoft sets the upper limit based on the processor's nominal performance. However, due to technologies like Turbo Boost, the processor can exceed this limit, driving utilization above 100%. This is counterintuitive, as most users expect 100% to be the maximum. To avoid confusion, Microsoft caps the display at 100%, which distorts the intended representation of CPU utilization and makes it ambiguous. This means that the Task Manager may show 100% utilization even though the CPU is performing above its nominal capacity.

Task Manager is the default source for CPU utilization, and people often trust it blindly. However, if other tools disagree, it doesn't necessarily mean they're incorrect. Both Processor Time and Processor Utility have their merits, but the ultimate goal is to identify when a server is overloaded and take action to alleviate it quickly. Identifying thresholds that correspond to this goal, regardless of the measurement approach, should satisfy the requirement, along with ensuring the sample size and frequency match the SLA.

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
