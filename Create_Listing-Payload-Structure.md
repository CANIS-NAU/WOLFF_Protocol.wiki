# Brief Function Description:
This function will take the appropriate parameter values for making the Etsy create_listing function call (documented here: https://github.com/CANIS-NAU/WOLFF_API_Plugins/wiki/Service-Mappings) and encode & place those encoded parameter values in the payload array (which is an array of bytes of length 13). To decode the encoded contents of the payload, a program must know about the placing of encoded parameter values in the payload array.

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

In addition to the above information, the payload array will also have an Application_ID (indicating the payload is for which application, defined here: https://github.com/CANIS-NAU/WOLFF_Protocol/blob/master/ApplicationMapping.h) and Service_ID (indicating the Etsy service (i.e: create_listing) which should receive the payload content, defined here: https://github.com/CANIS-NAU/WOLFF_Protocol/blob/master/etsy_service_mapping.h). The encoding scheme is implemented in the EncodeForCreateListing() function at https://github.com/CANIS-NAU/WOLFF_Protocol/blob/master/etsy.h which places the encoded values inside the payload array in the following manner:

|Payload Array Index|Content at the Index|
|:---:|:---:|
| **index = 0**| Application_ID (2^8 = 256 Unique Application_ID)|










 















