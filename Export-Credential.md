
NAME

    Export-Credential
    
SYNTAX

    Export-Credential [-Path] <string> [-InputObject] <pscredential> [[-KeyPhrase] <string>] [-WhatIf] [-Confirm]  [<CommonParameters>]
    
    
PARAMETERS

    -Confirm
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      cf
        Dynamic?                     false
        
    -InputObject <pscredential>
        
        Required?                    true
        Position?                    1
        Accept pipeline input?       true (ByValue)
        Parameter set name           (All)
        Aliases                      Credential
        Dynamic?                     false
        
    -KeyPhrase <string>
        
        Required?                    false
        Position?                    2
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -Path <string>
        
        Required?                    true
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -WhatIf
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      wi
        Dynamic?                     false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
    
INPUTS

    System.Management.Automation.PSCredential
    
    
OUTPUTS

    System.Object
    
ALIASES

    None
    

REMARKS

    Get-Help cannot find the Help files for this cmdlet on this computer. It is displaying only partial help.
        -- To download and install Help files for the module that includes this cmdlet, use Update-Help.
        -- To view the Help topic for this cmdlet online, type: "Get-Help Export-Credential -Online" or 
           go to http://dfch.biz/biz/dfch/PS/System/Utilities/Export-Credential/.




