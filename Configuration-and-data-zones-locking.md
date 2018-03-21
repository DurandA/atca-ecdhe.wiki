In order to use cryptographic operations, the ATECC608A should lock its configuration first. The crypto chip contains an EEPROM divided into three zones: data zone, configuration zone and OTP zone.

Secret keys and certificates are stored in the data zone which is divided into slots. Table 2-3 summarizes slots addressing and usage. Private keys used for ECDSA or ECDH can be stored on slots 0-7, which are configured from the configuration zone.

Default slots 0-7 configuration is shown on the following table:

|         | 508A   | 608A   | atca_test_config.yaml |
|---------|--------|--------|-----------------------|
| slot[0] | 0x2083 | 0x2083 | 0x6487                |
| slot[1] | 0x2087 | 0x2087 | 0x6487                |
| slot[2] | 0x208F | 0x208F | 0x6487                |
| slot[3] | 0x8FC4 | 0x8FC4 | 0x6487                |
| slot[4] | 0x8F8F | 0x8F8F | 0x0F80                |
| slot[5] | 0x8F8F | 0x8F8F | 0x8F8F                |
| slot[6] | 0x8F8F | 0x8F9F | 0x8F9F                |
| slot[7] | 0x8FAF | 0x8FAF | 0x2082                |

## Configuration Zone

The configuration zone contains the manufacturing identification data, general device and system configuration information, and access policy control values for the slots within the data zone.

