
NAME

    ConvertTo-Base64
    
SYNOPSIS

    Encodes a string to a BASE64 encoded string.
    
SYNTAX

    ConvertTo-Base64 [[-InputObject] <String>] [<CommonParameters>]
    
    
DESCRIPTION

    Encodes a string to a BASE64 encoded string.
    
    Input can be either a positional or named parameters of type string or an 
    array of strings. The Cmdlet accepts pipeline input.
    

PARAMETERS

    -InputObject <String>
        
        Required?                    false
        Position?                    1
        Default value                
        Accept pipeline input?       true (ByValue, ByPropertyName)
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

    
    C:\PS>ConvertTo-Base64 "This is an encoded string."
    
    
    VGhpcyBpcyBhbiBlbmNvZGVkIHN0cmluZy4=
    
    String is passed as a positional parameter to the Cmdlet.
    
    
    
    
    
EXAMPLE2

    
    C:\PS>ConvertTo-Base64 -InputObject "This is an encoded string."
    
    
    VGhpcyBpcyBhbiBlbmNvZGVkIHN0cmluZy4=
    
    String is passed as a named parameter to the Cmdlet.
    
    
    
    
    
EXAMPLE3

    
    C:\PS>ConvertTo-Base64 -InputObject "string1","string2"
    
    
    c3RyaW5nMQ==
    c3RyaW5nMg==
    
    Strings are passed as an implicit array to the Cmdlet.
    
    
    
    
    
EXAMPLE4

    
    C:\PS>ConvertTo-Base64 -InputObject @("string1", "string2")
    
    
    c3RyaW5nMQ==
    c3RyaW5nMg==
    
    Strings are passed as an explicit array to the Cmdlet.
    
    
    
    
    
EXAMPLE5

    
    C:\PS>@("string1", "string2") | ConvertTo-Base64
    
    
    c3RyaW5nMQ==
    c3RyaW5nMg==
    
    Strings are piped as an explicit array to the Cmdlet.
    
    
    
    
    
EXAMPLE6

    
    C:\PS>"This is an another encoded string." | ConvertTo-Base64
    
    
    VGhpcyBpcyBhbiBhbm90aGVyIGVuY29kZWQgc3RyaW5nLg==
    
    String is piped to the Cmdlet.
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/System/Utilities/ConvertTo-Base64/ 




