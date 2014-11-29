
NAME

    Test-CmdletDocumentation
    
SYNOPSIS

    Tests the documentation of a Cmdlet.
    
SYNTAX

    Test-CmdletDocumentation [-InputObject] <Object> [-All] [-ExamplesMinimum <Int32>] [-ParametersExclude <String[]>] [-As <String>] [-WhatIf] 
    [-Confirm] [<CommonParameters>]
    
    Test-CmdletDocumentation [-InputObject] <Object> [-Synopsis] [-Description] [-Link] [-Notes] [-Inputs] [-Outputs] [-HelpUri] 
    [-SupportsShouldProcess] [-DefaultParameterSetName] [-Examples] [-ExamplesMinimum <Int32>] [-Parameters] [-ParametersExclude <String[]>] 
    [-Functionality] [-As <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    
DESCRIPTION

    Tests the documentation of a Cmdlet.
    
    This Cmdlet lets you test for the existence working of inline help and 
    documentation of a Cmdlet or advanced function.
    

PARAMETERS

    -InputObject <Object>
        One ore more Cmdlets to test
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    -All [<SwitchParameter>]
        Performs all available tests on the specified Cmdlet
        
        Required?                    false
        Position?                    named
        Default value                True
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Synopsis [<SwitchParameter>]
        Tests if the Cmdlet has defined a '.SYNOPSIS' section
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Description [<SwitchParameter>]
        Tests if the Cmdlet has defined a '.DESCRIPTION' section
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Link [<SwitchParameter>]
        Tests if the Cmdlet has defined a '.LINK' section
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Notes [<SwitchParameter>]
        Tests if the Cmdlet has defined a '.NOTES' section
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Inputs [<SwitchParameter>]
        Tests if the Cmdlet has defined a '.INPUTS' section
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Outputs [<SwitchParameter>]
        Tests if the Cmdlet has defined a '.OUTPUTS' section
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -HelpUri [<SwitchParameter>]
        Tests if the Cmdlet has defined a 'HelpUri' attribute in 'CmdletBinding'
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -SupportsShouldProcess [<SwitchParameter>]
        Tests if the Cmdlet has defined a 'SupportsShouldProcess' attribute in 'CmdletBinding'
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -DefaultParameterSetName [<SwitchParameter>]
        # Tests if the Cmdlet has defined a 'ConfirmImpact' attribute in 'CmdletBinding'
        [ValidateSet('None', 'Low', 'Medium', 'High')]
        [Parameter(Mandatory = $false, ParameterSetName = 'param')]
        [string] $ConfirmImpact
        ,

        Tests if the Cmdlet has defined a 'DefaultParameterSetName' attribute in 'CmdletBinding'
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Examples [<SwitchParameter>]
        Tests if the Cmdlet has defined at least the specified number of '.EXMAMPLE' sections
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ExamplesMinimum <Int32>
        Specifies the minimum number of examples the Cmdlet should supply
        
        Required?                    false
        Position?                    named
        Default value                1
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Parameters [<SwitchParameter>]
        Tests if the Cmdlet defined a description for all its parameters
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ParametersExclude <String[]>
        Specifies the parameters to be excluded from the 'Parameters' check
        
        Required?                    false
        Position?                    named
        Default value                @("WhatIf", "Confirm", "Verbose")
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Functionality [<SwitchParameter>]
        Tests if the Cmdlet defined a '.FUNCTIONALITY'
        
        Required?                    false
        Position?                    named
        Default value                False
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

    
    C:\PS>Test-CmdletDocumentation Get-Command -All
    
    
    Performs all tests on the Cmdlet "Get-Command".
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/System/Utilities/Test-CmdletDocumentation/ 




