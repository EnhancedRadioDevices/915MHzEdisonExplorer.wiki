915MHz RF Explorer block

This Edison Block makes use of a TI CC1110 RF transciever to allow a connected Edison to communicate on the 915MHz band. It is also capable of transmitting at 868MHz (a small antenna alteration will make it much more efficient at that band).

The 915MHz Edison Explorer Block allows an Intel Edison to serve as a bridge from WiFi or Bluetooth to a 915MHz protocol, such as Z-wave, Zigbee, or other manufacturer specific protocols.

# Antenna Tuning

The [[antennas can be tuned|antenna_tuning]] to improve RF performance.

# Known Issues

See [[the list of errors|rev1_error_list]] for descriptions and mitigations. These issues apply to the pre-production prototype hardware revision.

# Using the Board

[[Linux Install Instructions for the Intel Edison]]

[[Serial Over USB with the Explorer Board]]

# Applications

For use with Z-wave, 6LowPan, etc.

For Smart Meters, see Wireless-M bus: http://www.ti.com/tool/wmbus


# Supporting Software

For the firmware that goes on the CC1110 itself, see:

- https://github.com/EnhancedRadioDevices/subg_rfspy

For the software that runs on the Edison to communicate with the CC1110, see :

- https://github.com/EnhancedRadioDevices/915MHzEdisonExplorer_SW