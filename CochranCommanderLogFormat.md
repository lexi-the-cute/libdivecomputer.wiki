# Cochran Commander Log Format #

The Commander logs a 256 byte log for each dive. The first 128 bytes is the dive-start log containing information known at the start of the dive. The remaining 128 bytes is the dive-end log containing summary information about the dive.

```
struct cochran_cmdr_log_t {
    // Pre-dive 128 bytes
    unsigned char minutes, seconds;         // 2 bytes
    unsigned char day, hour, year, month;   // 4 bytes
    unsigned char sample_start_offset[4];   // 4 bytes
    unsigned char start_timestamp[4];       // 4 bytes
    unsigned char pre_dive_timestamp[4];    // 4 bytes
    unsigned char unknown1[6];              // 6 bytes
    unsigned char water_conductivity;       // 1 byte [0=low, 2=high]
    unsigned char unknown2[5];              // 5 bytes
//30
    unsigned char sample_pre_event_offset[4];// 4 bytes
    unsigned char unknown3[4];              // 4 bytes
    unsigned char start_battery_voltage[2]; // 2 bytes [/256]
//40
    unsigned char unknown4[2];              // 2 bytes
    unsigned char start_sgc[2];             // 2 bytes
    unsigned char unknown5[1];              // 1 byte
    unsigned char start_temp[1];            // 1 byte
    unsigned char unknown6[10];             // 10 bytes
//56
    unsigned char start_depth[2];           // 2 byte [/4]
    unsigned char unknown7[4];              // 4 bytes
    unsigned char start_psi[2];             // 2 bytes LE
    unsigned char unknown8[4];              // 4 bytes
    unsigned char sit[2];                   // 2 bytes
//70
    unsigned char number[2];                // 2 bytes
    unsigned char unknown9[1];              // 1 byte
    unsigned char altitude;                 // 1 byte [/4 = kft]
    unsigned char unknown10[28];            // 28 bytes
    unsigned char alarm_depth[2];           // 2 bytes
    unsigned char unknown11[4];             // 4 bytes
//108
    unsigned char repetitive_dive;          // 1 byte
    unsigned char unknown12[3];             // 3 bytes
    unsigned char start_tissue_nsat[16];    // 16 bytes [/256]

    // Post-dive 128 bytes
    unsigned char sample_end_offset[4];     // 4 bytes
    unsigned char unknown13[21];            // 21 bytes
    unsigned char temp;                     // 1 byte
    unsigned char unknown14[12];            // 12 bytes
    unsigned char bt[2];                    // 2 bytes [minutes]
    unsigned char max_depth[2];             // 2 bytes [/4]
    unsigned char avg_depth[2];             // 2 bytes
    unsigned char unknown15[38];            // 38 bytes
    unsigned char o2_percent[4][2];         // 8 bytes

    unsigned char unknown16[19];            // 19 bytes
    unsigned char sample_interval[1];       // 1 byte [seconds]
    unsigned char unknown17[2];             // 2 bytes
    unsigned char end_tissue_nsat[16];      // 16 bytes [/256]
} __attribute__((packed));
```
