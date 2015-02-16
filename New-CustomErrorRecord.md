
NAME

    New-CustomErrorRecord
    
SYNOPSIS

    Creates a custom error record.
    
SYNTAX

    New-CustomErrorRecord [[-ExceptionString] <String>] [[-idError] <String>] [[-ErrorCategory] {NotSpecified | OpenError | CloseError | DeviceError | 
    DeadlockDetected | InvalidArgument | InvalidData | InvalidOperation | InvalidResult | InvalidType | MetadataError | NotImplemented | NotInstalled | 
    ObjectNotFound | OperationStopped | OperationTimeout | SyntaxError | ParserError | PermissionDenied | ResourceBusy | ResourceExists | ResourceUnavailable 
    | ReadError | WriteError | FromStdErr | SecurityError | ProtocolError | ConnectionError | AuthenticationError | LimitsExceeded | QuotaExceeded | 
    NotEnabled}] [[-TargetObject] <PSObject>] [<CommonParameters>]
    
    
DESCRIPTION

    Creates a custom error record.
    

PARAMETERS

    -ExceptionString <String>
        The name of the semaphore.
        
        Required?                    false
        Position?                    1
        Default value                Unspecified CustomError encountered.
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -idError <String>
        An optional switch parameter with which to create the semaphore in the global namespace.
        
        Required?                    false
        Position?                    2
        Default value                1
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ErrorCategory
        A number of milliseconds the Cmdlet should try to acquire the resource before giving up. By default this value is -1, which describes an infinite 
        timeout.
        
        Required?                    false
        Position?                    3
        Default value                NotSpecified
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -TargetObject <PSObject>
        An optional count of times the semaphore should have initialls free (thus initially reserving a number of instances). By default all instances are 
        "free" and thus not reserved.
        
        Required?                    false
        Position?                    4
        Default value                $PsCmdlet
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
INPUTS

    See PARAMETER section for a description of input parameters.
    
    For more information about input parameters see 'help about_Functions_Advanced_Parameters'.
        
    
    
    
OUTPUTS

    This Cmdlet returns a [System.Management.Automation.ErrorRecord] parameter. On failure it returns $null.
    
    For more information about output parameters see 'help about_Functions_OutputTypeAttribute'.
        
    
    
    
NOTES

    
    
        Requires Powershell v3.
        
        Requires module 'biz.dfch.PS.System.Logging'.
        
        
        This function is used to create a PowerShell ErrorRecord
    
EXAMPLE1

    
    C:\PS>Creates
    
    
    New-CustomErrorRecord -Name "biz-dfch-MySemaphore"
    
    
    
    
    
EXAMPLE2

    
    C:\PS>Perform a login to a StoreBox server with username and encrypted password.
    
    
    New-CustomErrorRecord -UriPortal 'https://promo.ds01.swisscom.com' -Username 'PeterLustig' -Credentials [PSCredentials]
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/System/Utilities/New-CustomErrorRecord/ 




