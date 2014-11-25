
NAME

    ConvertFrom-CmdletHelp
    
SYNOPSIS

    Converts the inline help of a Cmdlet to a Markdown compatible output.
    
SYNTAX

    ConvertFrom-CmdletHelp [-InputObject] <Object> [-As <String>] [-Path <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    ConvertFrom-CmdletHelp -ModuleName <Object> [-As <String>] [-Path <String>] [-ExcludeDefaultCommandPrefix] [-WhatIf] [-Confirm] 
    [<CommonParameters>]
    
    
DESCRIPTION

    Converts the inline help of a Cmdlet to a Markdown compatible output.
    
    With this Cmdlet you can publish the inline help of your Cmdlets to markdown 
    compatible repositories or wikis like Github, Bitbucket etc.
    

PARAMETERS

    -InputObject <Object>
        
        Required?                    true
        Position?                    1
        Default value                $MyInvocation.MyCommand.Name
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    -ModuleName <Object>
        
        Required?                    true
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -As <String>
        
        Required?                    false
        Position?                    named
        Default value                default
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Path <String>
        
        Required?                    false
        Position?                    named
        Default value                $PWD
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ExcludeDefaultCommandPrefix [<SwitchParameter>]
        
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

    
OUTPUTS

    
NOTES

    
    
        See module manifest for required software versions and dependencies at: 
        http://dfch.biz/biz/dfch/PS/System/Utilities/biz.dfch.PS.System.Utilities.psd1/
    
EXAMPLE1

    
    C:\PS>ConvertFrom-CmdletHelp Get-Help -As GridView
    
    
    This will convert the inline help of the 'Get-Help' Cmdlet to markdown and 
    display it in a GridView that will be opened in a separate window.
    
    
    
    
    
EXAMPLE2

    
    C:\PS>ConvertFrom-CmdletHelp Get-Help
    
    
    This will convert the inline help of the 'Get-Help' Cmdlet to markdown and 
    display the output on the console.
    
    
    
    
    
EXAMPLE3

    
    C:\PS>ConvertFrom-CmdletHelp Get-Help, Get-Command -As file
    
    
    This will convert the inline help of the 'Get-Help' and 'Get-Command' to 
    markdown and write it to a file named 'Cmdlet.md' in the current directory.
    
    
    
    
    
EXAMPLE4

    
    C:\PS>ConvertFrom-CmdletHelp Get-Help, Get-Command -As file -Path C:\data
    
    
    This will convert the inline help of the 'Get-Help' and 'Get-Command' to 
    markdown and write it to a file named 'Cmdlet.md' in 'C:\data'.
    
    
    
    
    
    
RELATED LINKS

    Online Version http://dfch.biz/biz/dfch/PS/System/Utilities/ConvertFrom-CmdletHelp/ 




