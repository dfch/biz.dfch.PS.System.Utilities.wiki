
NAME

    ConvertFrom-Hashtable
    
SYNOPSIS

    Converts a hashtable to a PSCustomObject
    
SYNTAX

    ConvertFrom-Hashtable [-InputObject] <Object> [<CommonParameters>]
    
    
DESCRIPTION

    Converts a hashtable to a PSCustomObject
    
    Input can be either a positional or named parameters of type hashtable or an 
    array of hashtables. The Cmdlet accepts pipeline input.
    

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

    
    C:\PS>ConvertFrom-Hashtable @{ "key" = "value" }
    
    
    key
    ---

    value
    
    Hashtable is passed as a positional parameter to the Cmdlet.
    
    
    
    
    
EXAMPLE2

    
    C:\PS>$ht = @{ "key" = "value" };
    
    
    $ht | ConvertFrom-Hashtable;
    key
    ---

    value
    
    Hashtable is piped to the Cmdlet.
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/System/Utilities/ConvertFrom-Hashtable/ 




