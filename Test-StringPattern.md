
NAME

    Test-StringPattern
    
SYNTAX

    Test-StringPattern [-InputObject] <Object> [-Guid] [-Extract]  [<CommonParameters>]
    
    Test-StringPattern [-InputObject] <Object> [-Urn] [-Extract]  [<CommonParameters>]
    
    Test-StringPattern [-InputObject] <Object> [-Type <string> {guid | urn | hp | hp4345 | hp3027 | lx544 | scan}] [-Extract]  
    [<CommonParameters>]
    
    
PARAMETERS

    -Extract
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -Guid
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           guid
        Aliases                      None
        Dynamic?                     false
        
    -InputObject <Object>
        
        Required?                    true
        Position?                    0
        Accept pipeline input?       true (ByValue)
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -Type <string>
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           type
        Aliases                      None
        Dynamic?                     false
        
    -Urn
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           urn
        Aliases                      None
        Dynamic?                     false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
    
INPUTS

    System.Object
    
    
OUTPUTS

    System.Object
    
ALIASES

    None
    

REMARKS

    Get-Help cannot find the Help files for this cmdlet on this computer. It is displaying only partial help.
        -- To download and install Help files for the module that includes this cmdlet, use Update-Help.
        -- To view the Help topic for this cmdlet online, type: "Get-Help Test-StringPattern -Online" or 
           go to http://dfch.biz/biz/dfch/PS/System/Utilities/Get-ComObjectType/.




