# Cochran Dive Events #

Dive events are all bytes above 0x80, so there are 128 possible event bytes. Below is a list of the known events.

Not all events apply to every Cochran computer.

| Event | Bytes | Description |
|-------|-------|-------------|
| 0xA8  |   1   | Entered PDI mode (post dive interval) |
| 0xA9  |   1   | Exited PDI mode |
| 0xAB  |   5   | Raise deco ceiling by 10 ft, bytes 0-1: deepest stop minutes, bytes 2-3: total stop minutes |
| 0xAD  |   5   | Lower deco ceiling by 10 ft, bytes 0-1: deepest stop minutes, bytes 2-3: total stop minutes |
| 0xBD  |   1   | Switched to nomal PO2 setting |
| 0xC0  |   1   | Switched to FO2 21% mode |
| 0xC1  |   1   | Ascent rate greater than limit |
| 0xC2  |   1   | Low battery warning |
| 0xC3  |   1   | CNS Oxygen toxicity warning |
| 0xC4  |   1   | Depth exceeds user set point |
| 0xC8  |   1   | PO2 too high |
| 0xCC  |   1   | Low Cylinder 1 pressure |
| 0xCE  |   1   | Non-decompression warning |
| 0xCD  |   1   | Switched to deco blend |
| 0xD0  |   1   | Breathing rate alarm |
| 0xD3  |   1   | Low gas 1 flow rate |
| 0xD6  |   1   | Depth is less than ceiling |
| 0xD8  |   1   | End decompression mode |
| 0xE1  |   1   | End ascent rate warning |
| 0xE2  |   1   | Low SBAT battery warning |
| 0xE3  |   1   | Switched to FO2 mode |
| 0xE5  |   1   | Switched to PO2 mode |
| 0xE8  |   1   | PO2 too low warning |
| 0xEE  |   1   | End non-decompresison warning |
| 0xEF  |   1   | Switch to blend 2 |
| 0xF0  |   1   | Breathing rate alarm |
| 0xF3  |   1   | Switch to blend 1 |
| 0xF6  |   1   | End Depth is less than ceiling |
