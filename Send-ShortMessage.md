
NAME

    Send-ShortMessage
    
SYNOPSIS

    Sends a short message (SMS) to a Short Message Provider
    
SYNTAX

    Send-ShortMessage [-InputObject] <Object> [-Message] <String> -Credential <Object> [-MaxCredits <Int32>] [-MaxParts <Int32>] [-Provider <String>] 
    [-WhatIf] [-Confirm] [<CommonParameters>]
    
    
DESCRIPTION

    Sends a short message (SMS) to a Short Message Provider
    
    Multiple numbers can be piped to the Cmdlet. Numbers must be in international 
    format (only numbers, no leading zero, '+', space or '-').
    
    Currently 'Clickatell' is the only supported provider. Messages are sent via 
    the REST API (https://www.clickatell.com/help/apidocs/).
    

PARAMETERS

    -InputObject <Object>
        Specifies the recipient's telephone number
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    -Message <String>
        Specfies the message to send. This can be larger than 160 characters and 
        will be automatically concatenated (depending on MaxParts parameter).
        
        Required?                    true
        Position?                    2
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Credential <Object>
        Specifies the authentication token, can be either a plain string or a PSCredential object
        
        Required?                    true
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -MaxCredits <Int32>
        Specify the maximum credits to spend on the message,
        this setting might have no effect when overriden in provider's API definition
        
        Required?                    false
        Position?                    named
        Default value                0
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -MaxParts <Int32>
        Specifies the maximum parts of the message (if longer than 160 chars),
        this setting might have no effect when overriden in provider's API definition
        
        Required?                    false
        Position?                    named
        Default value                0
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Provider <String>
        Specifies the provider via which to send the message
        
        Required?                    false
        Position?                    named
        Default value                Clickatell
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -WhatIf [<SwitchParameter>]
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Confirm [<SwitchParameter>]
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
INPUTS

    You can pipe an array of telephone numbers (as String objects) to the Cmdlet.
        
    
    
    
OUTPUTS

    The Cmdlet returns a hashtable per recipient containing the following keys:
    accepted       True|False depending on result of operation
    apiMessageId   message id of SMS sent
    to             recipient of message
    code           error code if sending failed
    description    error description if sending message failed
        
    
    
    
NOTES

    
    
        See module manifest for required software versions and dependencies at: 
        http://dfch.biz/biz/dfch/PS/System/Utilities/biz.dfch.PS.System.Utilities.psd1/
    
EXAMPLE1

    
    C:\PS>Send-ShortMessage 27999112345 'hello, world!' e2c479178dd741aabe4d05c25db9b9b3
    
    
    Name                           Value
    ----                           -----

    apiMessageId                   2249157aa12e410398ce8e72f6108a36
    accepted                       True
    to                             27999112345
    
    Send an SMS to '27999112345' (Clickatell test range) with the message text 'hello, world!' 
    and the authentication token 'e2c479178dd741aabe4d05c25db9b9b3'.
    
    === HTTP REQUEST ===

    POST https://api.clickatell.com/rest/message HTTP/1.1
    Authorization: Bearer e2c479178dd741aabe4d05c25db9b9b3
    X-Version: 1
    User-Agent: Mozilla/5.0 (Windows NT; Windows NT 6.1; en-US) WindowsPowerShell/3.0
    Content-Type: application/json
    Host: api.clickatell.com
    Content-Length: 46
    
    {"text":"'hello, world!","to":["27999112345"]}
    
    === HTTP RESPONSE ===

    HTTP/1.1 202 Accepted
    Date: Mon, 16 Feb 2015 07:35:05 GMT
    Server: Apache
    Content-Length: 109
    Content-Type: application/json
    
    {"data":{"message":[{"accepted":true,"to":"27999112345","apiMessageId":"2249157aa12e410398ce8e72f6108a36"}]}}
    
    
    
    
    
EXAMPLE2

    
    C:\PS>'27999112345',27999112346' | Send-ShortMessage -Message 'hello, world!' e2c479178dd741aabe4d05c25db9b9b3
    
    
    Send an SMS to '27999112345' and '27999112346' with the message text 'hello, world!' 
    and the authentication token 'e2c479178dd741aabe4d05c25db9b9b3'.
    
    
    
    
    
EXAMPLE3

    
    C:\PS>'333' | Send-ShortMessage -Message 'hello, world!' e2c479178dd741aabe4d05c25db9b9b3
    
    
    Name                           Value
    ----                           -----

    apiMessageId                   
    accepted                       False
    to                             333
    code                           105
    description                    Invalid Destination Address
    
    Tries to send an SMS to '333' with the message text 'hello, world!' and the authentication 
    token 'e2c479178dd741aabe4d05c25db9b9b3'. This fails as the specified telephone number is invalid.
    
    === HTTP REQUEST ===

    POST https://api.clickatell.com/rest/message HTTP/1.1
    Authorization: Bearer e2c479178dd741aabe4d05c25db9b9b3
    X-Version: 1
    User-Agent: Mozilla/5.0 (Windows NT; Windows NT 6.1; en-US) WindowsPowerShell/3.0
    Content-Type: application/json
    Host: api.clickatell.com
    Content-Length: 37
    Connection: Keep-Alive
    
    {"text":"hello, world!","to":["333"]}
    
    === HTTP RESPONSE ===

    HTTP/1.1 400 Bad Request
    Date: Mon, 16 Feb 2015 07:34:26 GMT
    Server: Apache
    Content-Length: 208
    Connection: close
    Content-Type: application/json
    
    {"data":{"message":[{"accepted":false,"to":"333","apiMessageId":"","error":{"code":"105","description":"Invalid Destination 
    Address","documentation":"http://www.clickatell.com/help/apidocs/error/105.htm"}}]}}
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/System/Utilities/Send-ShortMessage/ 




