
NAME

    Format-IPAddress
    
SYNOPSIS

    Formats a given string IPv4 address with either leading or non-leading zeros.
    
SYNTAX

    Format-IPAddress [-InputObject] <Object> [-ToRfcFormat] [-Validate] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    Format-IPAddress [-InputObject] <Object> [-ToLeadingZero] [-Validate] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    
DESCRIPTION

    Formats a given string IPv4 address with either leading or non-leading zeros.
    Optionally the given address is validated.
    

PARAMETERS

    -InputObject <Object>
        Specifies the IPv4 address to convert
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    -ToLeadingZero [<SwitchParameter>]
        Specifies if the address should formatted with leading zeros, e.g. '010.001.001.001'
        
        Required?                    false
        Position?                    named
        Default value                True
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ToRfcFormat [<SwitchParameter>]
        Specifies if the address should formatted without leading zeros, e.g. '10.1.1.1'
        
        Required?                    false
        Position?                    named
        Default value                True
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Validate [<SwitchParameter>]
        Specifies if the given address should be validated
        
        Required?                    false
        Position?                    named
        Default value                True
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

    Either an IPv4 address in string format or an array of IPv4 addresses in string format.
        
    
    
    
OUTPUTS

    [string]
    Either an IPv4 address in string format or an array of IPv4 addresses in string format.
        
    
    
    
NOTES

    
    
        See module manifest for required software versions and dependencies at: 
        http://dfch.biz/biz/dfch/PS/System/Utilities/biz.dfch.PS.System.Utilities.psd1/
    
EXAMPLE1

    
    C:\PS>Format-IPAddress "10.001.001.001"
    
    
    10.1.1.1

    
    Formats the specified address to RFC compliant address format.
    
    
    
    
    
EXAMPLE2

    
    C:\PS>'1.1.1.1','2.2.2.2' | Format-IPAddress -ToLeadingZero
    
    
    001.001.001.001

    002.002.002.002

    
    Formats the specified addresses to zero-padded addresses.
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/System/Utilities/Format-IPAddress/ 




