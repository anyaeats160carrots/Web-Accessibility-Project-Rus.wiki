# API

### Request
    POST https://cya.azure-mobile.net/api/hasalts HTTP/1.1
    Body:
    { html: html(string) }  

#### Response
    Status code: 200 (OK)  
    Headers: Content-length, Content-type  
    Body:  
    { passed: true/false }  

#### Description
Checks if all All non-text content that is presented to the user has a text alternative. Returns true if they do, false if they don't.   
More on this requirement http://www.w3.org/WAI/WCAG20/quickref/#qr-text-equiv-all

### Request
    POST https://cya.azure-mobile.net/api/uniqueids HTTP/1.1
    Body:
    { html: html(string) }  

#### Response
    Status code: 200 (OK)  
    Headers: Content-length, Content-type  
    Body:  
    { passed: true/false }  

#### Description
Checks if elements do not contain duplicate attributes, and any IDs are unique. Returns true if they do, false if they don't.  
More on this guideline: http://www.w3.org/WAI/WCAG20/quickref/#qr-ensure-compat-parses

### Request
    POST https://cya.azure-mobile.net/api/all HTTP/1.1
    Body:
    { html: html(string) }  

#### Response
    Status code: 200 (OK)  
    Headers: Content-length, Content-type  
    Body:  
    { failed: [requirement(,requirement)], passed [requirement(,requirement)]}  
    requirement: 
    { text: /description of the requirement/, link: /link to WCAG page/}

#### Description
Checks for all currently implemented requirements. Returns the list of passed and not passed requirements.