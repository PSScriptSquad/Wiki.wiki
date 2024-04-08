Networking devices are typically monitored via the simple Network management protocol (SNMP). That said, gathering statics via API is also possible if the device supports it. Devices via SNMP provide a tree like structure of properties by object identifiers (OID). These OIDs are made up of numbers and dots. Device vendors provide management information base (MIB) files which are a collection of definitions that define the OIDs.

For example, the vendor specific MIB says the OID 1.3.6.1.4.1.4413.1.1.43.1.15.1.3 contains the value for the highest temperature currently reported by any sensor on the unit.
Unifi does not clearly provide the MIBs for their equipment. The two most commonly suggested MIBs (UBNT-MIB.mib & UBNT-UniFi-MIB.mib) are outdated and completely useless. Between this deficiency and many others, it is obvious Unifi is SOHO. However, upper management is convinced Unifi is top of class enterprise equipment. At any rate, we are using US-48 switches for our data center switching. In my opinion, for this use-case Unifi is not the best choice. I need to monitor our network, so I’m stuck with figuring out how to make that happen.

I am using PRTG to monitor our environment.

Using Paessler’s SNMP tester, I traversed the OID tree, which is called a walk. I started the walk at 1.3.6.1.4.1, which was determined with a little Googling. The walk resulted in thousands of OIDs returned, but without the definitions you can’t tell what the values are for. Using my favorite MIB website (https://www.circitor.fr/Mibs/Search.php) which contains thousands of MIBs from many vendors, I hoped to find a usable MIB. I noticed that all the OIDs were starting with 1.3.6.1.4.1.4413.1.1, so I searched for that on Circitor.

This returned 3 results and EdgeSwitch-REF-MIB looked the most promising. MIBs can be dependent on one another, so I ended up downloading these from that site:

* EdgeSwitch-REF-MIB
* EdgeSwitch-SWITCHING-MIB
* EdgeSwitch-LOGGING-MIB
* EdgeSwitch-INVENTORY-MIB
* EdgeSwitch-BOXSERVICES-PRIVATE-MIB

I imported these MIBs into the Paessler MIB importer tool. Since these MIBs are not Unifi specific I wanted to verify that the OID values and MIB definitions correlation made sense and matched the CLI show commands. They did. However, there are many definitions within the MIBs that don't exist at all on the switch.

MIBs provide a DNS type lookup where it turns OIDs into symbolic names. Instead of just specifying the OID like this 1.3.6.1.4.1.4413.1.1.1.1.4.9.0 you would put this EdgeSwitch-SWITCHING-MIB::agentSwitchCpuProcessPercentageUtilization instead. This requires adding the MIB to the PRTG config, which is easy to do. However, it does not appear to work for all SNMP sensors, so I’m skipping this step.

I wanted to monitor CPU, memory, temperature, trunk interfaces, and maybe key access port statistics with critical servers connected.

## CPU
Using the Paessler MIB Importer tool with those MIBs imported, I found “agent switch cpu process total utilization” residing at OID 1.3.6.1.4.1.4413.1.1.1.1.4.9.0. This returns a string like this “ 5 Secs ( 40.5992%) 60 Secs ( 30.4219%) 300 Secs ( 28.6936%)” Using the SNMP Custom string sensor within PRTG you can extract numerical values from the string using regex. Unfortunately, you can only extract 1 value per string. I wish you could create multiple channels with this sensor that would correlate to the regex groups.

Head on over to https://regex101.com/ and learn regex. After hundreds of complex PowerShell scripts, regex isn’t so bad any more. I used to hate it more than UniFi switches, but not anymore. Put “ 5 Secs ( 40.5992%) 60 Secs ( 30.4219%) 300 Secs ( 28.6936%)” in the TEST STRING box and start building a regular expression to extract the numbers from the string. I don't want to teach how to write regex expressions in this guide so here are a couple of ways to make that happen:

* `^.*5 Secs \(.*?%\).*60 Secs \( (.*?)%\).*300 Secs.*\(.*?%\)$`
* `(\d+\.\d+).*?(\d+\.\d+).*?(\d+\.\d+)`

I suggest you play with the examples provided to learn how it works.

Configure the SNMP Custom string sensor in PRTG:

1. OID Settings
    1. OID: 1.3.6.1.4.1.4413.1.1.1.1.4.9.0

2. Keyword Search
    1. Response Must Include: `^.*5 Secs \(.*?%\).*60 Secs \( (.*?)%\).*300 Secs.*\(.*?%\)$`
    2. Search Method: Regular expression

3. Extended Processing
    1. Interpret Result As: String
    2. Numeric Value Extraction: Use a regular expression for extraction
    3. Regular Expression: `^.*5 Secs \( .*?%\).*60 Secs \( (.*?)%\).*300 Secs.*\( .*?%\)$`
        1. Parentheses in regex are special. They signify a parsed group. Backslash is used to escape, so the next character is taken at face value and not as a special symbol.
    4. Index of Capturing Group: 2
        1. For PRTG the index starts at 1 and the whole matching string counts as the 1st match. On the right side of the [regex101](https://regex101.com/) site under match information you can see the groups. So group 1 will be index 2 in PRTG. So for the expression defined above use 2.

4. Click save

You can go to the channel and edit the name. Also, you can go back to settings and set the parsed channel as the primary channel.

## Memory
1. Using the Peassler SNMP Tester get the total available memory on the switch by:
    1. Custom OID: 1.3.6.1.4.1.4413.1.1.1.1.4.2.0
    2. For me this number is 256232 KBytes

2. Add a new SNMP custom sensor
    1. Sensor Name: Memory
    2. OID: 1.3.6.1.4.1.4413.1.1.1.1.4.1.0
    3. save

3. Select the little gear beneath the channel
    1. Data: Select Display in percent of maximum
    2. Maximum (%): 256232

The number recorded in PRTG is exactly what the Unifi GUI reports, but the definition for 1.3.6.1.4.1.4413.1.1.1.1.4.1.0 makes it seem like the resulting value should be the percent free not the percent used. Not sure.

## Temperature
1. Add a new SNMP custom sensor
    1. Sensor Name: Temperature
    2. OID: 1.3.6.1.4.1.4413.1.1.43.1.15.1.3.1
    3. Unit String: C
    4. Click save

2. Edit the limits
    1. Upper error: 85
    2. Upper Warning: 76
    3. Lower Error: -5
    4. Click apply

These error thresholds came from an OID value on the switch, but you can set them to whatever you think is best.

## Interfaces
The default RMON PRTG sensor did a great job discovering the interfaces.