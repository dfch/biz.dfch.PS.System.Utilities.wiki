
NAME

    ConvertFrom-UrlEncoded
    
SYNOPSIS

    Decodes a UrlEncoded string.
    
SYNTAX

    ConvertFrom-UrlEncoded [-InputObject] <Object> [<CommonParameters>]
    
    
DESCRIPTION

    Decodes a UrlEncoded string.
    
    Input can be either a positional or named parameters of type string or an 
    array of strings. The Cmdlet accepts pipeline input.
    

PARAMETERS

    -InputObject <Object>
        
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

    
    C:\PS>ConvertFrom-UrlEncoded 'http%3a%2f%2fwww.d-fens.ch'
    
    
    http://www.d-fens.ch
    
    Encoded string is passed as a positional parameter to the Cmdlet.
    
    
    
    
    
EXAMPLE2

    
    C:\PS>ConvertFrom-UrlEncoded -InputObject 'http%3a%2f%2fwww.d-fens.ch'
    
    
    http://www.d-fens.ch
    
    Encoded string is passed as a named parameter to the Cmdlet.
    
    
    
    
    
EXAMPLE3

    
    C:\PS>ConvertFrom-UrlEncoded -InputObject 'http%3a%2f%2fwww.d-fens.ch', 'http%3a%2f%2fwww.dfch.biz%2f'
    
    
    http://www.d-fens.ch
    http://www.dfch.biz/
    
    Encoded strings are passed as an implicit array to the Cmdlet.
    
    
    
    
    
EXAMPLE4

    
    C:\PS>ConvertFrom-UrlEncoded -InputObject @("http%3a%2f%2fwww.d-fens.ch", "http%3a%2f%2fwww.dfch.biz%2f")
    
    
    http://www.d-fens.ch
    http://www.dfch.biz/
    
    Encoded strings are passed as an explicit array to the Cmdlet.
    
    
    
    
    
EXAMPLE5

    
    C:\PS>@("http%3a%2f%2fwww.d-fens.ch", "http%3a%2f%2fwww.dfch.biz%2f") | ConvertFrom-UrlEncoded
    
    
    http://www.d-fens.ch
    http://www.dfch.biz/
    
    Encoded strings are piped as an explicit array to the Cmdlet.
    
    
    
    
    
EXAMPLE6

    
    C:\PS>"http%3a%2f%2fwww.dfch.biz%2f" | ConvertFrom-UrlEncoded
    
    
    http://www.dfch.biz/
    
    Encoded string is piped to the Cmdlet.
    
    
    
    
    
EXAMPLE7

    
    C:\PS>$r = @("http%3a%2f%2fwww.d-fens.ch", 0, "http%3a%2f%2fwww.dfch.biz%2f") | ConvertFrom-UrlEncoded
    
    
    $r
    http://www.d-fens.ch
    0

    http://www.dfch.biz/
    
    In case one of the passed strings is not a UrlEncoded encoded string, the  
    plain string is returned. The pipeline will continue to execute and all  
    strings are returned.
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/System/Utilities/ConvertFrom-UrlEncoded/ 




