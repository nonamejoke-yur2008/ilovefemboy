Fz-S3 flash addresses

Board                           bootloader  partitions  firmware   ota_data
ESP32-S3 Super Mini             0x0         0x8000      0x10000    (none)
ESP32-S3 N16R8 (Fz_Port_S3)     0x0         0x8000      0x10000    0xBF0000
ESP32-S3 N16R8 (NoMMTN)         0x0         0x8000      0x10000    0xBF0000

Fz_Port_S3 uses the address table from the project owner (same as NoMMTN).
Its partition-table.bin, however, places the app (factory) at 0x20000 and otadata at 0x10000.
If Fz_Port_S3 does not boot after flashing, switch to the fallback:
  n16r8/manifest-alt-0x20000.json  (ota_data 0x10000, firmware 0x20000)
To switch: in projects.json change the Fz_Port_S3 manifest path to
  projects/fz-s3/n16r8/manifest-alt-0x20000.json
(or copy the content of the alt file into n16r8/manifest.json).
Always choose "Erase device" on the first install.
