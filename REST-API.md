# REST API

### Request
    POST https://cya.azure-mobile.net/hasalts HTTP/1.1

#### Required Headers 
Content-Length
Content-Type: text/html

### Response


### Description

Checks if all All non-text content that is presented to the user has a text alternative. Returns true if they do, false if they don't. 

More on this requirement http://www.w3.org/WAI/WCAG20/quickref/#qr-text-equiv-all

#### Example

### Request
    POST https://cya.azure-mobile.net/uniqueids HTTP/1.1

#### Required Headers 
Content-Length
Content-Type: text/html

### Response


### Description

Checks if elements do not contain duplicate attributes, and any IDs are unique. Returns true if they do, false if they don't. 

More on this guideline: http://www.w3.org/WAI/WCAG20/quickref/#qr-ensure-compat-parses

#### Example

### Request
    POST https://cya.azure-mobile.net/all HTTP/1.1

#### Required Headers 
Content-Length
Content-Type: text/html

### Response


### Description

Checks for all currently implemented requirements. Returns the list of not passed requirements.
#### Example