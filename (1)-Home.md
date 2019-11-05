# Brief Program Description:
This program encodes data for sending over LoRaWAN and decodes on the receiving end. Currently, it supports the encoding-decoding function for the Etsy application only.

# Structure of the Generalized Encoded LoRaWAN Payload:
During our initial testing of the LoRaWAN hardware, we found that the maximum payload length (including LoRaWAN headers) which can be sent without observing any kind of packet loss is 26 bytes. LoRaWAN header size varies between 13-28 bytes, depending on the LoRaWAN settings. For our purpose, we are assuming LoRaWAN header sizes to be 13 bytes. It leaves us 13 bytes for our encoded payload to be sent over the LoRa channel. We consider our payload to be an array of bytes (unsigned char) of length 13 and we allocate each cell in the array for storing information in the following manner:

|Index->|0|1|2|3|4|5|6|7|8|9|10|11|12
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|**Content at Index->**|Encoded Application_ID|Encoded Service_ID|Encoded Payload Data|Encoded Payload Data|Encoded Payload Data|Encoded Payload Data|Encoded Payload Data|Encoded Payload Data|Encoded Payload Data|Encoded Payload Data|Encoded Payload Data|Encoded Payload Data|Encoded Payload Data|





















