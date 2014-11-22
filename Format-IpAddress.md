
NAME

    Format-IPAddress
    
SYNTAX

    Format-IPAddress [-IPAddress] <string> [-ToRfcFormat] [-Validate]  [<CommonParameters>]
    
    Format-IPAddress [-IPAddress] <string> [-ToLeadingZero] [-Validate]  [<CommonParameters>]
    
    
PARAMETERS

    -IPAddress <string>
        
        Required?                    true
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      IPv4, ip
        Dynamic?                     false
        
    -ToLeadingZero
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           zero
        Aliases                      WithLeadingZero, zero
        Dynamic?                     false
        
    -ToRfcFormat
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           short
        Aliases                      NoLeadingZero, short
        Dynamic?                     false
        
    -Validate
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
    
INPUTS

    None
    
    
OUTPUTS

    System.Object
    
ALIASES

    None
    

REMARKS

    None




