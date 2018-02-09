# Cochran .CAN File Format #

Cochran's Analyzer v4.01 writes dive computer logs to a file ending in .CAN (referred to as CAN files.) These files contain the logbook information and sample data from Cochran dive computers.

The file can be encrypted. It's a weak encryption but it's enough to obfuscate the file data. Since this is your data you should be able to decrypt the file to obtain your data.

### File Overview ###

The first 64K of the file contains pointers to each dive stored in the file. The pointers are each 4 byte (LE) integers. This implies a 16K limit on the number of dives the file can hold. In reality it's 16,382 because the last eight bytes are used for other purposes. That should be enough dives for almost all divers.

The next byte is the version of the data format. For 4.01V it's 0x46.

The next 256 bytes are random numbers used as a key. Not all of these bytes are used as the key. To make the file harder to decrypt the designers decided to randomly alter the key length. The length can be found in the 257th byte.

The cipher is a simple one where the ciphertext character is added to the corresponding key character to obtain the cleartext. The key is reused as often as needed.

Complicating things, the file contains blocks of data, almost identical to the blocks of data as downloaded from a Cochran dive computer. Each block resets the encryption key. There is one exception where an off-by-one error has the key starting 1 byte further along.

## Step-by-Step Decryption ##

### Obtaining the Key ###

First obtain the key length. Take the value of the 8-bit uint stored at offset 0x40101 and add 1. That's the key length.

Now extract the key. Take key_length characters starting with 0x40001.

### Decrypt the File Header ###

At the following offsets decode by adding each key character to the ciphertext in order. When the key is exhausted, use the key over again. Continue until the next offset is reached.

| Offset |
|--------|
| 0x40102 |
| 0x4010e |
| 0x40b14 |
| 0x41b14 |
| 0x42b14 |
| 0x43b14 |
| 0x45414 |
| (4 byte value at 0x00000 |

This will result in decoding the header portion of the file.

The model of the computer this log file belongs to is located at 0x40131. Use this to determine whether to look for 256 or 512 byte logbooks. This value will be important while decypting dives and the model information is important to know how to treat the sample data.

### Decrypting Each Dive ###

Starting with the first pointer. Take the first 4 bytes of the file and convert them to a little-endian unsigned integer. This pointer points to the start of the first dive. Take the next four bytes and convert to a pointer. This gives the ending pointer of the first dive.

From this pointer decode from the following offsets (i.e. add these offsets to the pointer). Use the same technique as the header.

| Offset | Note |
|--------|------|
| 0x0000 | Start using key at second byte and reuse as normal |
| 0x0fff | |
| 0x1fff | |
| 0x2fff | |
| 0x48ff | |
| 0x4914 + logbook size | |
| end of dive data | |

### Parsing Dive Data ###

The dive data depends on the model of computer. The data will look almost identical to the data stream coming from a dive computer serial interface. Use that information to parse the dive.
