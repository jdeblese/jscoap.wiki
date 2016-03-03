# Types

## CoapMessage

Object with properties:
 * version - Number
 * type - one of coapMessageType
 * token - ArrayBuffer
 * tkl - token length as Number
 * code - one of coapMethod
 * id - Number
 * options - array of coapOption
 * payload - ArrayBuffer

## coapMessageType

Enum with values:
 * CON
 * NON
 * ACK
 * RST

## CoapOption

Object with properties:
 * option - one of coapOptionType
 * length - Number
 * value - String or Number

## coapOptionType

Enum with values:
 * IF_MATCH
 * URI_HOST
 * ETAG
 * IF_NONE_MATCH
 * URI_PORT
 * LOCATION_PATH
 * URI_PATH
 * CONTENT_FORMAT
 * MAX_AGE
 * URI_QUERY
 * ACCEPT
 * LOCATION_QUERY
 * PROXY_URI
 * PROXY_SCHEME
 * SIZE1

## coapCode

Enum with values:
 * CONTENT
 * NOTFOUND
 * BADREQ
 * CHANGED

## coapMethod

Enum with values:
 * GET
 * POST
 * PUT
 * DELETE

## coapContentFormats

Enum with values:
 * 0  - "text/plain;charset=utf-8"
 * 40 - "application/link-format"
 * 41 - "application/xml"
 * 42 - "application/octet-stream"
 * 47 - "application/exi"
 * 50 - "application/json"

# Methods

## _ArrayBuffer_ serialize(_CoapMessage_ coapMessage, _String_ coapHost)

Creates a CoAP packet using the CoAP message and the host

## _CoapMessage_ deserialize(_ArrayBuffer_ buffer)

Creates a CoAP message using the CoAP packet

## _CoapMessage_ initCoAPMessage(_CoapMessage_ coapMessage)

Initializes a blank CoAP Message

## _void_ createCoAPOption(_CoapOption_ requestOption, _coapOptionType_ optionNumber, _String|Number_ optionValue)

Sets a type and its value for a CoAP option

## _Number_ byteArr2int(_ArrayBuffer_ byteArr)

Converts a byte array to an integer

## _String_ byteArr2String(_ArrayBuffer_ byteArr)

Converts a byte array to a string

# Example

    var message = initCoAPMessage(new CoapMessage())
    var option = new CoapOption();
    createCoAPOption(option, coapOptionType.URI_PORT, 80);
    message.options.push(option);
    message.token = new Uint8Array([1, 2, 3]);
    message.tkl = message.token.length;
    message.payload = new Uint8Array([4, 5, 6]);
    var buffer = serialize(message, "10.0.0.1");
    var message2 = deserialize(buffer);