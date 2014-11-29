
NAME

    ConvertFrom-PSCustomObject
    
SYNOPSIS

    Converts a PSCustomObject to a Hashtable
    
SYNTAX

    ConvertFrom-PSCustomObject [-InputObject] <Object> [<CommonParameters>]
    
    
DESCRIPTION

    Converts a PSCustomObject to a Hashtable
    
    Input can be either a positional or named parameters of type PSCustomObject or an 
    array of PSCustomObjects. The Cmdlet accepts pipeline input.
    

PARAMETERS

    -InputObject <Object>
        Specifies a hashtable of array of hashtable to convert. Can also be piped to the Cmdlet.
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
INPUTS

    
OUTPUTS

    System.String
        
    
    
    
NOTES

    
    
        See module manifest for required software versions and dependencies at: 
        http://dfch.biz/biz/dfch/PS/System/Utilities/biz.dfch.PS.System.Utilities.psd1/
    
EXAMPLE1

    
    C:\PS>$psobj = ConvertFrom-Hashtable @{ "key" = "value" };
    
    
    ConvertFrom-PSCustomObject $psobj;
    Name   Value
    ----   -----

    key    value
    
    PSCustomObject is passed as a positional parameter to the Cmdlet.
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/System/Utilities/ConvertFrom-PSCustomObject/ 




