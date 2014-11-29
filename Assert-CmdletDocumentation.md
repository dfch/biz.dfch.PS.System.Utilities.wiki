
NAME

    Assert-CmdletDocumentation
    
SYNOPSIS

    Asserts the documentation of a Cmdlet.
    
SYNTAX

    Assert-CmdletDocumentation -InputObject <Object> [[-Path] <Object>] [-Suffix <String>] [-As <String>] [-WhatIf] [-Confirm] 
    [<CommonParameters>]
    
    
DESCRIPTION

    Asserts the documentation of a Cmdlet.
    
    This Cmdlet compares the output from Test-CmdletDocumentation against a 
    file and writes an error if the assertion fails. The asstion file is taken 
    from the specified path and derived from the Cmdlet name that was tested.
    

PARAMETERS

    -InputObject <Object>
        The result from Test-CmdletDocumentation
        
        Required?                    true
        Position?                    named
        Default value                
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    -Path <Object>
        Specifies a path to assertion files
        
        Required?                    false
        Position?                    1
        Default value                $PWD
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Suffix <String>
        Specifies the file name suffix of the assertion file
        
        Required?                    false
        Position?                    named
        Default value                .assert
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -As <String>
        Specifies the return format of the Cmdlet
        
        Required?                    false
        Position?                    named
        Default value                default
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

    
OUTPUTS

    System.String
        
    
    
    
NOTES

    
    
        See module manifest for required software versions and dependencies at: 
        http://dfch.biz/biz/dfch/PS/System/Utilities/biz.dfch.PS.System.Utilities.psd1/
    
EXAMPLE1

    
    C:\PS>"Get-Command" | Test-CmdletDocumentation | Assert-CmdletDocumentation -Path C:\assertions
    
    
    Performs all tests on the Cmdlet "Get-Command". The Cmdlet looks in the 
    specified path for the assertion file.
    You can generate the assertion file by saving the output from "Test-CmdletDocumentation" 
    to a file with the ".assert" extension.
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/System/Utilities/Assert-CmdletDocumentation/ 




