# Overview
BLE rate test is an zephyr application intended to check BLE data throughput. The applications creates a BLE peripheral device which is controlled over CLI. At present test data is sent as an attribute notification, but other methods may be added in future. The application is intended to be used with NRF Connect or other BLE test APP running on host.

## Rate test details
The application can notify an attribute with a payload of user configured size at user configured rate. Each attribute payload contains a hexadecimal timestamp and sequence number encoded in the beginning and in the end. Timestamp has 6 digits with resoultion of 100us. Sequence number is incremented from 0 to 99 and rolls over. The rest of payload id filled by random numbers. Attribute payloads are generated at user defined rate and put on to a notification queue in one thread. Another thread reads the attributes from the queue and sends notifications. Notification status is printed to CLI. In case of queue overflow an error message in is generated. User can check logs on the central device to see if all any notifications where dropped.
The attribute used for test is  12341101-5678-9abc-0000-000000000000 located in service  12341100-5678-9abc-0000-000000000000

## Command list

### rate notify <0|1>
This command is used to enable/disable notifications

### rate interval <interval in ms>
This command is used to set interval between notifications. (default is r33ms)

### rate datasize <size in bytes (1..200)>
This command is used to set payload size in bytes. (default is 200)

### rate btparam <min int> <max int> [latency] [timeout]
This command is used to request BT connection patameters updates. All times should be integer provided in ms (aome rounding may occur)

### rate pairinfo
Print paired devices info

### rate unpair
Unpair all devices

### rate confirm
Confirm pairing. (RFU, we use CLI to display passcode at present)

## Other details
* The application advertises HID profile (copy of zephyr HID example). This is intended to allow smaller connection interval on iPhone.
* The actual throughput depends on central BT stack implementation.
* Adjusting connection interval may result in throughput change.