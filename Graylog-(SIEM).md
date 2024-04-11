## Install Graylog

## Time
Make sure the time zone of the server is correct. All three need to be the same!

![image2](https://github.com/PSScriptSquad/Wiki/assets/51250006/1470002b-8e97-452c-a7b4-bb7daa68c6a8)

## Message Processors
Change the “Message Processors Configuration” under System\Configurations to match Pipeline Processor must be after “Message Filter Chain”.

![image1](https://github.com/PSScriptSquad/Wiki/assets/51250006/f29fd4f8-44a7-4f1f-892d-b0ac760f44ff)

## Indexes
Create your indexes by going to System\Indices. Indexes allow for unique retention policies and helps keep different data organized:

* pf Snort Alerts
* pfBlockerNG
* pfFilterLog
* pfSense General
* pfZeek

## Streams
Streams route messages to indexes and can have pipelines applied for complex data manipulation. 
* Snort Alerts
    * gl2_source_input **must** match exactly 621aef122987fb607d69baf0
    * message **must** match regular expression `^snort\[.+\]: \[.+\](.+)`
* pfSense Filter
    * gl2_source_input **must** match exactly 621aef122987fb607d69baf0
    * message **must** match regular expression `^filterlog\[.+\]:(.+)`
* pfSense General
    * gl2_source_input **must** match exactly 621aef122987fb607d69baf0
    * message **must not** match regular expression `^filterlog\[.+\]:(.+)|^snort\[.+\]: \[.+\](.+)`

Remember to enable the streams. Never cross the streams!

## Pipeline
Create a Pipeline for SNORT and associate it with the Snort Alerts stream created above.

![image3](https://github.com/PSScriptSquad/Wiki/assets/51250006/0e2c51a9-c3d0-47c4-9563-d88311d73ecc)

## Rule

```
rule "Extract Snort alert fields"
when
  has_field("message")
then
  let m = regex("^\\s?\\[(\\d+):(\\d+):(\\d+)\\] (.+?) \\[Classification: (.+?)\\] \\[Priority: (\\d+)] \\{(.+?)\\} ((?:\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3})|(?:(?:[0-9a-fA-F]{1,4}:){7,7}[0-9a-fA-F]{1,4}|(?:[0-9a-fA-F]{1,4}:){1,7}:|(?:[0-9a-fA-F]{1,4}:){1,6}:[0-9a-fA-F]{1,4}|(?:[0-9a-fA-F]{1,4}:){1,5}(?::[0-9a-fA-F]{1,4}){1,2}|(?:[0-9a-fA-F]{1,4}:){1,4}(?::[0-9a-fA-F]{1,4}){1,3}|(?:[0-9a-fA-F]{1,4}:){1,3}(?::[0-9a-fA-F]{1,4}){1,4}|(?:[0-9a-fA-F]{1,4}:){1,2}(?::[0-9a-fA-F]{1,4}){1,5}|[0-9a-fA-F]{1,4}:(?:(?::[0-9a-fA-F]{1,4}){1,6})|:(?:(?::[0-9a-fA-F]{1,4}){1,7}|:)|fe80:(?::[0-9a-fA-F]{0,4}){0,4}%[0-9a-zA-Z]{1,}|::(?:ffff(?::0{1,4}){0,1}:){0,1}(?:(?:25[0-5]|(?:2[0-4]|1{0,1}[0-9]){0,1}[0-9])\\.){3,3}(?:25[0-5]|(?:2[0-4]|1{0,1}[0-9]){0,1}[0-9])|(?:[0-9a-fA-F]{1,4}:){1,4}:(?:(?:25[0-5]|(?:2[0-4]|1{0,1}[0-9]){0,1}[0-9])\\.){3,3}(?:25[0-5]|(?:2[0-4]|1{0,1}[0-9]){0,1}[0-9]))):(\\d{1,5})? -> ((?:\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3})|(?:(?:[0-9a-fA-F]{1,4}:){7,7}[0-9a-fA-F]{1,4}|(?:[0-9a-fA-F]{1,4}:){1,7}:|(?:[0-9a-fA-F]{1,4}:){1,6}:[0-9a-fA-F]{1,4}|(?:[0-9a-fA-F]{1,4}:){1,5}(?::[0-9a-fA-F]{1,4}){1,2}|(?:[0-9a-fA-F]{1,4}:){1,4}(?::[0-9a-fA-F]{1,4}){1,3}|(?:[0-9a-fA-F]{1,4}:){1,3}(?::[0-9a-fA-F]{1,4}){1,4}|(?:[0-9a-fA-F]{1,4}:){1,2}(?::[0-9a-fA-F]{1,4}){1,5}|[0-9a-fA-F]{1,4}:(?:(?::[0-9a-fA-F]{1,4}){1,6})|:(?:(?::[0-9a-fA-F]{1,4}){1,7}|:)|fe80:(?::[0-9a-fA-F]{0,4}){0,4}%[0-9a-zA-Z]{1,}|::(?:ffff(?::0{1,4}){0,1}:){0,1}(?:(?:25[0-5]|(?:2[0-4]|1{0,1}[0-9]){0,1}[0-9])\\.){3,3}(?:25[0-5]|(?:2[0-4]|1{0,1}[0-9]){0,1}[0-9])|(?:[0-9a-fA-F]{1,4}:){1,4}:(?:(?:25[0-5]|(?:2[0-4]|1{0,1}[0-9]){0,1}[0-9])\\.){3,3}(?:25[0-5]|(?:2[0-4]|1{0,1}[0-9]){0,1}[0-9]))):(\\d{1,5})?\\R?", to_string($message.message));

  set_field("snort_alert", true);

  set_field("generator_id", m["0"]);
  set_field("signature_id", m["1"]);
  set_field("signature_revision_id", m["2"]);

  set_field("description", m["3"]);
  set_field("classification", m["4"]);
  set_field("priority", to_long(m["5"]));
  set_field("protocol", m["6"]);

  set_field("src_addr", m["7"]);
  set_field("src_port", to_long(m["8"]));

  set_field("dst_addr", m["9"]);
  set_field("dst_port", to_long(m["10"]));
end
```

## Extractors

```
{
  "extractors": [
    {
      "title": "pfSense filterlog: IPv4 ICMP Unreachable Protocol",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,TOS,ECN,TTL,ID,Offset,Flags,Protocol_id,Protocol,Length,SourceIP,DestIP,ICMP_Type,pf_icmp_destination_ip,pf_icmp_protocol_id"
          }
        }
      ],
      "order": 5,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*)$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),4,.*,(?i)(icmp),.*,unreachproto,.*$"
    },
    {
      "title": "pfSense filterlog: IPv6 UDP",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,Class,FlowLabel,HopLimit,Protocol,Protocol_id,Length,SourceIP,DestIP,SourcePort,DestPort,DataLength"
          }
        }
      ],
      "order": 3,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*)$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),6,.*,(?i)(udp),.*$"
    },
    {
      "title": "pfSense filterlog: IPv4 UDP",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,TOS,ECN,TTL,ID,Offset,Flags,Protocol_id,Protocol,Length,SourceIP,DestIP,SourcePort,DestPort,DataLength"
          }
        }
      ],
      "order": 1,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*)$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),4,.*,(?i)(udp),.*$"
    },
    {
      "title": "pfSense filterlog: IPv6 TCP",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,Class,FlowLabel,HopLimit,Protocol,Protocol_id,Length,SourceIP,DestIP,SourcePort,DestPort,DataLength,pf_tcp_flags,pf_tcp_sequence_number,pf_tcp_ack_number,pf_tcp_window,pf_tcp_urg,pf_tcp_options"
          }
        }
      ],
      "order": 2,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*)$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),6,.*,(?i)(tcp),.*$"
    },
    {
      "title": "pfSense filterlog: IPv4 TCP",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,TOS,ECN,TTL,ID,Offset,Flags,Protocol_id,Protocol,Length,SourceIP,DestIP,SourcePort,DestPort,DataLength,pf_tcp_flags,pf_tcp_sequence_number,pf_tcp_ack_number,pf_tcp_window,pf_tcp_urg,pf_tcp_options"
          }
        }
      ],
      "order": 0,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*)$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),4,.*,(?i)(tcp),.*$"
    },
    {
      "title": "pfSense filterlog: IPv4 ICMP Echo",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,TOS,ECN,TTL,ID,Offset,Flags,Protocol_id,Protocol,Length,SourceIP,DestIP,ICMP_Type,ICMP_ID,ICMP_Sequence"
          }
        }
      ],
      "order": 4,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*)$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),4,.*,(?i)(icmp),.*,(request|reply),.*$"
    },
    {
      "title": "pfSense filterlog: IPv4 ICMP TStamp",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,TOS,ECN,TTL,ID,Offset,Flags,Protocol_id,Protocol,Length,SourceIP,DestIP,ICMP_Type,ICMP_ID,ICMP_Sequence"
          }
        }
      ],
      "order": 9,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*)$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),4,.*,(?i)(icmp),.*,tstamp,.*$"
    },
    {
      "title": "pfSense filterlog: IPv4 ICMP Unreachable Port",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,TOS,ECN,TTL,ID,Offset,Flags,Protocol_id,Protocol,Length,SourceIP,DestIP,ICMP_Type,pf_icmp_destination_ip,pf_icmp_protocol_id,pf_icmp_port"
          }
        }
      ],
      "order": 6,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*)$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),4,.*,(?i)(icmp),.*,unreachport,.*$"
    },
    {
      "title": "pfSense filterlog: IPv4 ICMP Unreachable Other",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,TOS,ECN,TTL,ID,Offset,Flags,Protocol_id,Protocol,Length,SourceIP,DestIP,ICMP_Type,pf_icmp_description"
          }
        }
      ],
      "order": 7,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*)$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),4,.*,(?i)(icmp),.*,(unreach|timexceed|paramprob|redirect|maskreply),.*$"
    },
    {
      "title": "pfSense filterlog: IPv4 ICMP TStamp Reply",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,TOS,ECN,TTL,ID,Offset,Flags,Protocol_id,Protocol,Length,SourceIP,DestIP,ICMP_Type,ICMP_ID,ICMP_Sequence,pf_icmp_otime,pf_icmp_rtime,pf_icmp_ttime"
          }
        }
      ],
      "order": 10,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*)$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),4,.*,(?i)(icmp),.*,tstampreply,.*$"
    },
    {
      "title": "pfSense filterlog: IPv4 ICMP Need Frag",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,TOS,ECN,TTL,ID,Offset,Flags,Protocol_id,Protocol,Length,SourceIP,DestIP,ICMP_Type,pf_icmp_destination_ip,pf_icmp_mtu"
          }
        }
      ],
      "order": 8,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*)$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),4,.*,(?i)(icmp),.*,needfrag,.*$"
    },
    {
      "title": "pfSense filterlog: IPv4 ICMP Default",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,TOS,ECN,TTL,ID,Offset,Flags,Protocol_id,Protocol,Length,SourceIP,DestIP,ICMP_Type,pf_icmp_description"
          }
        }
      ],
      "order": 11,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*)$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),4,.*,(?i)(icmp),.*,(?!(request|reply|unreachproto|unreachport|unreach|timexceed|paramprob|redirect|maskreply|needfrag|tstamp|tstampreply)),.*$"
    },
    {
      "title": "pfSense filterlog: IPv6 ICMP Default",
      "extractor_type": "regex",
      "converters": [
        {
          "type": "csv",
          "config": {
            "column_header": "RuleNumber,SubruleNumber,Anchor,Tracker,Interface,Reason,Action,Direction,IPVersion,Class,FlowLabel,HopLimit,Protocol,Protocol_id,Length,SourceIP,DestIP"
          }
        }
      ],
      "order": 0,
      "cursor_strategy": "copy",
      "source_field": "message",
      "target_field": "FilterData",
      "extractor_config": {
        "regex_value": "^(.*),$"
      },
      "condition_type": "regex",
      "condition_value": "^.*,(in|out),6,.*,(?i)(ICMPv6),.*$"
    }
  ],
  "version": "4.2.6"
}
```

## pfSense config
Install Telegraf

```
[[inputs.tail]]
  files = ["/var/log/pfblockerng/dnsbl.log"]
  name_suffix = "_dnsbl"
  data_format = "csv"
  csv_delimiter = ","
  csv_tag_columns = ["destination","source","tld"]
  csv_column_names = ["BlockType","timestamp","destination","source","call","BlockMethod","BlockList","tld","DefinedList","hitormiss"]

[[inputs.tail]]
  files = ["/var/log/pfblockerng/ip_block.log"]
  name_suffix = "_ipblock"
  data_format = "csv"
  csv_delimiter = ","
  csv_tag_columns = ["GeoIP","FeedName","SrcIP","DstIP"]
  csv_column_types = ["string","string","string","string","string","int","int","string","string","string","string","string","string","string","string","string","string","string","string","string","string"]
  csv_column_names = ["timestamp","TrackerID","Interface","InterfaceName","action","IPVersion","ProtocolID","Protocol","SrcIP","DstIP","SrcPort","DstPort","Dir","GeoIP","AliasName","IPEvaluated","FeedName","ResolvedHostname","ClientHostname","ASN","DuplicateEventStatus"]
```