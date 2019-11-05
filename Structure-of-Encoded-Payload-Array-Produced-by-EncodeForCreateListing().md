# Brief Description:
The EncodeForCreateListing() function will take the appropriate parameter values for making the Etsy create_listing function call (documented here: https://github.com/CANIS-NAU/WOLFF_API_Plugins/wiki/Service-Mappings) and encode & place those encoded parameter values in the payload array (which is an array of bytes of length 13) for sending over the LoRa channel to the Gateway. To decode the encoded contents of the payload, a program must know about the placement of encoded parameter values in the payload array.

# Placement of Encoded Parameter Values in the Payload Array for Etsy create_listing Function Call:

Following parameters are needed for making a create_listing function call from a user end device (described in detail in the above link):

* Title
* Description
* Quantity
* Price
* Who_Made
* When_Made
* Shipping_Template
* is_Supply

In addition to the above information, the payload array will also have an Application_ID (indicating the payload is for which application, defined here: https://github.com/CANIS-NAU/WOLFF_Protocol/blob/master/ApplicationMapping.h) and Service_ID (indicating the service of the application (i.e: create_listing of Etsy) which should receive the payload content, defined here: https://github.com/CANIS-NAU/WOLFF_Protocol/blob/master/etsy_service_mapping.h). The encoding scheme is implemented in the **EncodeForCreateListing()** function at https://github.com/CANIS-NAU/WOLFF_Protocol/blob/master/etsy.h which places the encoded values inside the payload array in the following manner:
|:---:|:---:|
|Payload Array Index|Content at the Index|
|:---:|:---|
| **index 0:**| **Application_ID** <br> (8 bits, 2^8 = 256 Unique Application_ID)|
| **index 1:**| **Service_ID** <br> (8 bits, 2^8 = 256 Unique Service_ID)|
| **index 2:**| **Title** <br> 8-bit code indicating the 'Title' phrase from a pre-defined list of 'Title' phrases. <br> (defined at https://github.com/CANIS-NAU/WOLFF_Protocol/blob/master/etsy_service_mapping.h).
| **index 3:**| **Description** <br> 8-bit code indicating the 'Description' phrase from a pre-defined list of 'Description' phrases. <br> (defined at https://github.com/CANIS-NAU/WOLFF_Protocol/blob/master/etsy_service_mapping.h)
| **index 4:**| **Quantity** <br> 8 bits (Bits 0-7) with possible range of values [0,255].
| **index 5:**| **Price: Part B** <br> 8-bits representing the integral portion of the price.
| **index 6:**| **Price: Part A** <br> 8 bits (Bits 0-7). <br> **Bits 0,1,2,3** = fractional portion of the price. <br> **Bits 4,5,6,7** = integral portion of the price.
| **index 7:**| Codes for **Who_Made**, **When_Made**, and **is_Supply**. <br> 8-bits (Bits 0-7).  <br> **Bit 0 :** Value of is_Supply (1 = true, 0 = false). <br> **Bits 1-3:** Code indicating the When_Made phrase from a list of pre-defined phrases. <br>  **Bits 4-7:** Code indicating the Who_Made phrase from a list of pre-defined phrases. <br> The codes and phrases are defined here:https://github.com/CANIS-NAU/WOLFF_Protocol/blob/master/etsy_service_mapping.h
| **index 8 - index 12:**| Shipping template id. <br> An 11-digit integral number. <br> Possibly unique to each user.
 
# How to decode the encoded message:

Having knowledge about the positions of the encoded parameter contents in the payload array, decoding is done by accessing and translating the encoded parameter values from the appropriate indices of the payload array. Example of decoding can be found here: https://github.com/CANIS-NAU/WOLFF_Protocol/blob/master/EtsyDecodeClientMessage.h  









 















