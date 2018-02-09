# Cochran Configuration Commands #

Cochran dive computers can be completely configured via serial interface. They can also have their tissue saturations cloned from one computer to another and firmware updates can be performed. I won't be covering these last two in this document.

**WARNING:** These commands write to the Cochran dive computer. Improperly writing to your dive computer may result in an unusable dive computer that cannot be fixed. These commands have not been tested at all. Use with extreme caution and with the risk entirely on yourself.

## Overview ##

Cochran configuration changes generally work with words (2 bytes) which means that two bytes are the smallest size of a write that can be performed.

Cochran configuration data is packed very tightly which is probably a remnant of their very first computers which were likely memory limited. Some single bytes contain several configurations which can be anything from 1 bit flags to 2 to 8 bit integers. The logic of what a flag means isn't consistent. Sometimes a 0 means on and other cases 1 indicates on.

## Basic Command ##

| Command | Description |
|---------|-------------|
| 0x5a 0xWW 0xXX 0xYY 0xZZ (wait for 0xAA heartbeat) 0xc3 | Update word 0xXXWW with bytes 0xYY and 0xZZ |

The basic command simply replaces two bytes (one word) in the configuration. This simple command allows one byte to address the 512 byte configuration block. Since configurations are packed, often several to a single word, you will need to know the other settings in the work. The way to deal with this is to read the configuration from the computer and when you make a change, first copy the word from the working configuration and use bit operations to alter the bits that store the setting you want to change. Then write the two bytes back. Re-read the configuration page to verify the setting was done correctly.
2e
The word specified in the command indexes directly into the config0 block. So you can retrieve these settings from the config0 block.

## List of Settings ##

The following settings use this byte/bit layout scheme

```
+-------------------------------+
|    Byte 0     |    Byte 1     |
+-------------------------------+
|7|6|5|4|3|2|1|0|7|6|5|4|3|2|1|0|
+-------------------------------+
```

### Cochran EMC-20H ###

The following should work with the EMC-20H, however be aware that not all models of EMC-20H have all features enables and some of these settings may not be present or effective.

Question marks (?) indicate a bit is set but there is no information on what it means.

|    |    | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 | Coding | Units | Low | High | Increment | Default | Name |
|----|----|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|--------|-------|-----|------|-----------|---------|------|
| a5 | 00 |   |   | x | x | x | x | x | x |   |   |   |   |   |   |   |   |   | minutes | 0 | 59 | 1 | 0 | Alarm time
|    |    |   |   |   |   |   |   |   |   | x |   |   |   |   |   |   |   |   |  | On=0 | Off=1 | | 1 | Alarm clock
|    |    |   |   |   |   |   |   |   |   |   |   |   | x | x | x | x | x |  | hours | 0 | 23 | | 0 | Alarm time
| a7 | 00 | x | x | x | x | x | x | x | x |   |   |   |   |   |   |   |   | /256 | % | 0 | 75 | 1 | 0 | Conservatism
|    |    |   |   |   |   |   |   |   |   |   |   |   | ? | ? |   | ? |   |  |  |  |  |  | |
| a8 | 00 | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | LE/256 | ATA | 0.5 | 1.5 | 0.01 | 0.7 | Normal dive PO2 set point, PO2 set point !#1
| a9 | 00 | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | LE/256 | ATA | 0.5 | 1.5 | 0.01 | 0.7 | Decompression dive PO2 set point, PO2 set point !#2
| b1 | 00 | x | x | x | x | x | x | x | x |   |   |   |   |   |   |   | x | LE | feet | 0 | 410 | 1 | 0 | Blend !#3 ascent depth activate
| b2 | 00 | x | x | x | x | x | x | x | x |   |   |   |   |   |   |   | x | LE | feet | 0 | 410 | 1 | 0 | Blend !#2 ascent depth activate
| b3 | 00 | x | x | x | x | x | x | x | x |   |   |   |   |   |   | x | x | LE | minutes | 0 | 999 | 1 | 600 | Blend !#2 bottom time activate minutes
| b6 | 00 | x | x | x | x | x | x | x | x |   |   |   |   |   | x | x | x | LE/60 | minutes | 10 | 30 | 1 | 20 | Post dive surface interval minutes
| b7 | 00 | x | x | x | x | x | x | x | x |   |   |   |   |   |   |   | x | LE/256 | ATA | 0.5 | 1.99 | 0.01 | 1.4 | PO2 high point alarm
| b8 | 00 | x | x | x | x | x | x | x | x |   |   |   |   |   |   |   | x | LE | feet | 30 | 410 | 1 | 130 | Depth alarm
| ba | 00 |   |   | x | x | x | x | x | x |   |   |   |   |   |   |   |   |  | ft/min | 20 | 60 | 1 | 60 | Ascent rate alarm
| bb | 00 |   | x | x | x | x | x | x | x |   |   |   |   |   |   |   |   |  | CNS | 40 | 80 | 1 | 50 | CNS high point alarm
|    |    |   |   |   |   |   |   |   |   |   |   | x | x | x | x | x | x | x |  | OTU | 40 | 80 | 1 | 50 | OTU high point alarm
| bc | 00 |   |   |   | x | x | x | x | x |   |   |   |   |   |   |   |   |  | seconds | 3 | 10 | 1 | 6 | Alternate screen viewing time
|    |    |   |   |   |   |   |   |   |   |   |   |   | x | x | x | x | x |  | seconds | 0 | 20 | 1 | 6 | Taclite on time
| bd | 00 | ? |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  |  |  |  |  | |
|    |    |   |   | x |   |   |   |   |   |   |   |   |   |   |   |   |   |  |  |  | Normal=0 | Reduced=1 | |  | Temperature dependent conservancy
|    |    |   |   | x |   |   |   |   |   |   |   |   |   |   |   |   |   |  |  | Fixed=0 | Proportional=1 | |  | Ascent rate bar graph
|    |    |   |   |   | ? |   |   |   |   |   |   |   |   |   |   |   |   |  |  |  |  | |  | |
|    |    |   |   |   |   | ? |   |   |   |   |   |   |   |   |   |   |   |  |  |  |  | |  | |
|    |    |   |   |   |   |   | x |   |   |   |   |   |   |   |   |   |   |  |  | Disable=0 | Enable=1 | |  | Blend !#2 switching
|    |    |   |   |   |   |   |   | x |   |   |   |   |   |   |   |   |   |  |  | Off=0 | On=1 | |  | Altitude as one zone
|    |    |   |   |   |   |   |   |   | ? |   |   |   |   |   |   |   |   |  |  |  |  |  | |
|    |    |   |   |   |   |   |   |   |   | x | x |   |   |   |   |   |   |  |  || 0=Total, 1=Stop, 3=Both | |  | Decompression time display
|    |    |   |   |   |   |   |   |   |   |   |   |   | x |   |   |   |   |  |  | Disable=0 | Enable=1 | | | Blend !#3 switching
|    |    |   |   |   |   |   |   |   |   |   |   |   |   | x |   |   |   |  |  | Off=0 | On=1 | | | Variable ascent rate alarm
|    |    |   |   |   |   |   |   |   |   |   |   |   |   |   | x | x | x |  |  | 0 | 7 | 1 | | Ascent rate response
| be | 00 | x |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  |  | Off=0 | On=1 | |  | Repetitive dive dependency N2
|    |    |   |   |   |   | x |   |   |   |   |   |   |   |   |   |   |   |  |  | Off=0 | On=1 | | 0 | Training mode
|    |    |   |   |   |   |   | x |   |   |   |   |   |   |   |   |   |   |  |  | FO2=0 | PO2=1 | |   | Constant mode computation
|    |    |   |   |   |   |   |   |   |   | ? | ? |   |   |   |   |   |   |  |  |  |  | |  | |
|    |    |   |   |   |   |   |   |   |   |   |   | x | x | x |   |   |   |  |  | 0 | 7 | 1 |  | Remaining time response
|    |    |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   | x |  |  | Imperial=0 | Metric=1 | |  | Display units
| bf | 00 |   | x |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  |  | On=0 | Off=1 | |  | Audible alarm
|    |    |   |   | x |   |   |   |   |   |   |   |   |   |   |   |   |   |  |  | Off=0 | On=1 | | 0 | Clock functions
|    |    |   |   |   | x |   |   |   |   |   |   |   |   |   |   |   |   |  |  | Off=0 | On=1 | | 0 | Ceiling display divided by 10
|    |    |   |   |   |   | ? | ? |   |   |   |   |   |   |   |   |   |   |  |  |  | |  |  | |
|    |    |   |   |   |   |   |   | x |   |   |   |   |   |   |   |   |   |  |  | Disable=0 | Enable=1 | | 0 | Blend !#2 as first gas
|    |    |   |   |   |   |   |   |   | x |   |   |   |   |   |   |   |   |  |  | Disable=0 | Enable=1 | | 0 | Enable Helium computations
|    |    |   |   |   |   |   |   |   |   |   | ? |   |   |   |   |   |   |  |  |  |  |  | |  |
|    |    |   |   |   |   |   |   |   |   |   |   |   |   |   | x |   |   |  |  | Disable=0 | Enable=1 | |  | Automatic PO2/FO2 switching
|    |    |   |   |   |   |   |   |   |   |   |   |   |   |   |   | x |   |  |  | Disable=0 | Enable=1 | |  | Touch programming PO2/FO2 switch
| d1 | 00 | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | LE/256 | % | 5 | 99.9 | 0.1 | 21 | Blend !#1 O2 percentage
| d2 | 00 | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | LE/256 | % | 5 | 99.9 | 0.1 | 21 | Blend !#2 O2 percentage
| d3 | 00 | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | LE/256 | % | 5 | 99.9 | 0.1 | 21 | Blend !#3 O2 percentage
| db | 00 | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | LE/256 | % | 0 | 95.0 | 0.1 | 0 | Blend !#1 He percentage
| dc | 00 | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | LE/256 | % | 0 | 95.0 | 0.1 | 0 | Blend !#2 He percentage
| dd | 00 | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | LE/256 | % | 0 | 95.0 | 0.1 | 0 | Blend !#3 He percentage

### Setting EMC-20H Date and Time ###

The Cochran dive computer has an internal clock that counts seconds since Jan 1, 1992, 00:00:00 UTC. This clock is separate from the local time however both are usually used to timestamp events and logs.

To set the local time the following command is used;

| Command | Description |
|---------|-------------|
| (wait for 0xaa heartbeat) 0xa0 0xe4 0x03 0x00 0x06 0x00 0xSS 0xMM 0xHH 0xDD 0xMM 0xYY | Where 0xSS 0xMM 0xHH 0xDD 0xMM 0xYY are seconds, minutes, hours, day, month, year respectively |

### Cochran Commander ###

These values should work with Cochran Commander (w/Nitrox) computers. Be aware that there are several Commander models and each model has features enabled or disabled.

Question marks (?) indicate a bit is set but there is no information on what it means.

|    |    | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 | Coding | Units | Low | High | Increment | Default | Name |
|----|----|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|--------|-------|-----|------|-----------|---------|------|
| 3c | 00 |   |   | x | x | x | x | x | x |   |   |   |   |   |   |   |   |  | minute | 0 | 59 | 1 | 0 | Alarm minute
|    |    |   |   |   |   |   |   |   |   | x |   |   |   |   |   |   |   |  |  | On=0 | Off=1 |  | 0 | Alarm on
|    |    |   |   |   |   |   |   |   |   |   |   | x | x | x | x | x | x |  | hour | 0 | 23 | 1 | 0 | Alarm hour
| 3e | 00 | x | x | x | x | x | x | x | x |   |   |   |   |   |   |   |   |  | percentage | 0 | 50 | 1 | 0 | Conservatism
|    |    |   |   |   |   |   |   |   |   |   |   |   | ? | ? |   | ? |   |  |  |  |  |  |  |  |
| 43 | 00 | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | BE/256 | percentage | 21 | 50 | 0.1 | 21 | Blend !#1 O2 percentage
| 46 | 00 | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | BE/60 | minutes | 10 | 30 | 1 | 20 | Post dive surface interval
| 48 | 00 |   |   |   |   |   |   |   | x | x | x | x | x | x | x | x | x | BE/256 | ata | 0.5 | 1.59 | 0.01 | 1.4 | PO2 high alarm
| 49 | 00 |   |   |   |   |   |   |   | x | x | x | x | x | x | x | x | x | BE/256 | feet | 30 | 130 | 1 | 130 | Depth alarm
| 4b | 00 |   |   | x | x | x | x | x | x |   |   |   |   |   |   |   |   |  | feet/min | 20 | 60 | 1 | 60 | Fixed rate ascent alarm
| 4c | 00 |   | x | x | x | x | x | x | x |   |   |   |   |   |   |   |   |  | CNS% | 40 | 80 | 1 | 50 | CNS high alarm
| 4c | 00 |   |   |   |   |   |   |   |   |   | x | x | x | x | x | x | x |  | OTU | 40 | 80 | 1 | 50 | OTU high alarm
| 4d | 00 |   |   |   | x | x | x | x | x |   |   |   |   |   |   |   |   |  | seconds | 3 | 10 | 1 | 6 | Alternate screen viewing time
| 4d | 00 |   |   |   |   |   |   |   |   |   | x | x | x | x | x | x | x |  | seconds | 0 | 99 | 1 | 20 | Taclite on time
| 4e | 00 | ? |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  |  |  |  |  |  |  |
|    |    |   |   | x |   |   |   |   |   |   |   |   |   |   |   |   |   |  |  | Fixed=0 | Proportional=1 |  |  | Ascent rate bar graph
|    |    |   |   |   |   | ? |   |   | ? |   |   |   |   |   |   |   |   |  |  |  |  |  |  |  |
|    |    |   |   |   |   |   | x |   |   |   |   |   |   |   |   |   |   |  |  | Normal=0 | Reduced=1 |  |  | Temperature dependent nitrogen
|    |    |   |   |   |   |   |   | x |   |   |   |   |   |   |   |   |   |  |  | Off=0 | On=1 |  |  | Altitude as one zone
|    |    |   |   |   |   |   |   |   |   | x | x |   |   |   |   |   |   |  |  || Total=0, Stop=1, Both=3 |  |  | Decompression time display
|    |    |   |   |   |   |   |   |   |   |   |   |   |   | x |   |   |    |  |  | Off=0 | On=1 |  |  | Variable by depth ascent rate alarm
|    |    |   |   |   |   |   |   |   |   |   |   |   |   |   | x | x | x |  |  | 0 | 7 | 1 | 3 | Ascent rate response
| 4f | 00 | x |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  |  | Off=0 | On=1 |  |  | Repetitive dive dependent nitrogen
|    |    |   | x |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  |  | Off=0 | Off=1 |  | Off | Training mode on
|    |    |   |   |   | x |   |   |   |   |   |   |   |   |   |   |   |   |  |  | Imperial=0 | Metric=1 |  |  | Display units
|    |    |   |   |   |   |   |   |   |   | ? | ? |   |   |   |   |   |   |  |  |  |  |  |  |  |
|    |    |   |   |   |   |   |   |   |   |   |   | x | x | x |   |   |   |  |  | 0 | 7 | 1 | 3 | Remaining time response
| 50 | 00 |   | x |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  |  | On=0 | Off=1 |  |  | Audible beeper
|    |    |   |   | x |   |   |   |   |   |   |   |   |   |   |   |   |   |  |  | Off=0 | On=1 |  |  | Clock functions
|    |    |   |   |   | x |   |   |   |   |   |   |   |   |   |   |   |   |  |  | Off=0 | On=1 |  |  | Ceiling display divided by 10
|    |    |   |   |   |   | ? | ? |   |   |   |   |   |   |   |   |   |   |  |  |  |  |  |  |  |

### Setting Commander Date and Time ###

The Cochran dive computer has an internal clock that counts seconds since Jan 1, 1992, 00:00:00 UTC. This clock is separate from the local time however both are usually used to timestamp events and logs.

To set the local time the following command is used;

| Command | Description |
|---------|-------------|
| (wait for 0xaa heartbeat) 0xa0 0xce 0xfd 0x00 0x06 0x00 0xSS 0xMM 0xHH 0xDD 0xMM 0xYY | Where 0xSS 0xMM 0xHH 0xDD 0xMM 0xYY are seconds, minutes, hours, day, month, year respectively |


### Cochran Commander Early Version ###

These values should work with Cochran Commander computers circa 1995. Be aware that there are several Commander models and each model has features enabled or disabled.

Question marks (?) indicate a bit is set but there is no information on what it means.

|    | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 | Coding | Units | Low | High | Increment | Default | Name |
|----|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|--------|-------|-----|------|-----------|---------|------|
| 9f |   |   |   |   |   |   |   |   |   |   | x | x | x | x | x | x | LE  | Feet per Minute  | 20 |  60 | 1 |   60 | Ascent rate alarm limit
| b6 | x | x | x | x | x | x | x | x |   |   |   |   |   |   |   |   | LE  | 2 Feet       | 30 | 330 | 2 |  160 | Pre-dive planning maximum depth
|    |   |   |   |   |   |   |   |   | x | x | x | x | x | x | x | x | LE  |              |  0 |  50 | 1 |    0 | Conservatism
| b7 |   |   | x | x | x | x | x | x |   |   |   |   |   |   |   |   | LE  | Seconds      | 10 |  60 | 1 |   30 | Logbook viewing time
|    |   |   |   |   |   |   |   |   |   |   |   |   | x | x | x | x | LE  | Seconds      |  1 |   4 | 1 |    4 | Profile store period
| bc |   |   |   |   |   |   |   |   |   | x |   |   |   |   |   |   |     |              | Normal=0 | Reduced=1 |   |    0 | Temperature dependent nitrogen (normal = 0, reduced = 1)
|    |   |   |   |   |   |   |   |   |   |   |   |   |   |   | x |   |     |              | On=0 | Off=1 |   |    1 | Altitude < 2Kft/600M as one zone
| bd | x | x |   |   |   |   |   |   |   |   |   |   |   |   |   |   |     |              || total=0, stop=1, both=2 |  |  0 | Decompression time display (total = 0, stop =1, both = 2)
|    |   |   | x |   |   |   |   |   |   |   |   |   |   |   |   |   |     |              | Off=0 | On=1 |   |    0 | Backlight on display
|    |   |   |   |   | x |   |   |   |   |   |   |   |   |   |   |   |     |              | Off=0 | On=1 |   |    0 | Variable-by-depth ascent alarm
|    |   |   |   |   |   | x | x | x |   |   |   |   |   |   |   |   | LE  |              |  0 |   7 | 1 |    3 | Ascent rate response
|    |   |   |   |   |   |   |   |   |   |   |   |   | x |   |   |   |     |              | On=0 | Off=1 |   |    1 | Depth alarm
|    |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   | x |     |              | Imperial=0 | Metric=1 |   |    0 | Display units
| be |   | x |   |   |   |   |   |   |   |   |   |   |   |   |   |   |     |              |  Fixed=0 | Proportional=1 |   |    0 | Ascent rate bar graph
|    |   |   | x | x | x |   |   |   |   |   |   |   |   |   |   |   | LE  |              |  0 |   7 | 1 |    3 | Remaining time response
| bf |   |   |   |   |   |   | x | x | x | x | x | x | x | x | x | x | LE  | Feet         | 30 | 330 | 1 |  130 | Depth alarm depth limit

The command to use is:

| Command | Description |
|---------|-------------|
| (wait for 0xaa heartbeat) 0x5a 0xWW 0xYY 0xZZ | Where 0xWW is the address and 0xYY and 0xZZ are the data bytes |
| 0xc3 | Probably a command to reload config data. |

### Setting Early Commander Date and Time ###

The Cochran dive computer has an internal clock that counts seconds since Jan 1, 1992, 00:00:00 UTC. This clock is separate from the local time however both are usually used to timestamp events and logs.

To set the local time the following command is used;

| Command | Description |
|---------|-------------|
| (wait for 0xaa heartbeat) 0xa0 0x24 0xfd 0x00 0x04 0x00 0x33 0x44 0x11 0x22 | Where 0x11223344 is the number of seconds since Jan 1, 1992 |
