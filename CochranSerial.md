# Cochran Serial Parameters #

Initial connections to the device are made at 9600, n, 8, 2, with no flow control. The DC will not respond to commands until it is first prompted. Prompting the device with 1 flush of output queues and 6 flushes of input queues triggers the device to send a heartbeat byte of 0xAA every second. Commands sent before an AA byte is issued are ignored.

Most commands respond using the same serial parameters as used to send the command however large data transfers like logbook and sample download responses are sent at a higher rate. The rate depends on the DC model. The EMC baud rate is 825600bps while the Commander is 115200.

For example, to download a typical command, like a configuration block one would do this:

    Open port @ 9600, n, 8, 2, no fc
    Flush output
    Flush input (repeat 6 times)
    Wait to receive 0xAA heart beat byte
    Send 0x96 0x00
    Receive 512 bytes

However for a logbook download:

    Open port @9600, n, 8, 2, no fc
    Flush output
    Flush input (repeat 6 times)
    ... (previous commands)
    Wait to receive 0xAA heart beat byte
    Send 0x15 (4 byte address) (4 byte size) 0x05
    Reconfigure port to 825600
    Receive bytes
    Set port back to 9600

There is one exception to this protocol. To download the miscellaneous block of data we send one byte, wait for a heart beat then send the remaining command and wait for a response, this is how Analyst handles the communication. We may be able to perform a flush sequence to obtain the same result.

**NOTE:** The example shows opening the port for every command only to illustrate the settings. In practice the port is opened only once and all blocks of data can be downloaded.
