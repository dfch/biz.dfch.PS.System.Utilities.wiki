NAME

    Merge-Hashtable

SYNOPSIS

    Merges two hashtables and creates a resulting hashtable from both sources.

SYNTAX

    Merge-Hashtable [-Left] <Hashtable> [-Right] <Hashtable> [[-Action] <String>] [<CommonParameters>]


DESCRIPTION

    Merges two hashtables and creates a resulting hashtable from both sources.

    Input can be either a positional or named parameters of type hashtable. You
    can specify the merge behaviour via the 'Action' parameter.


PARAMETERS

    -Left <Hashtable>
        Specifies the first (left) input hashtable

        Required?                    true
        Position?                    1
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Right <Hashtable>
        Specifies the second (right) input hashtable

        Required?                    true
        Position?                    2
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Action <String>
        Specifies the action on how to merge hashtables
        'OverwriteLeft' and 'KeepRight'
            effectively copies the Right hashtable over the Left hashtable
        'OverwriteRight' and 'KeepLeft'
            effectively copies the Left hashtable over the Right hashtable
        'FailOnDuplicateKeys'
            effectively merges both hashtables and returns $null
            if the keys of both hashtables are not distinct
        'ThrowOnDuplicateKeys'
            effectively merges both hashtables and throws an exception
            if the keys of both hashtables are not distinct

        Required?                    false
        Position?                    3
        Default value                FailOnDuplicateKeys
        Accept pipeline input?       false
        Accept wildcard characters?  false

    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer and OutVariable. For more information, see
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

INPUTS


OUTPUTS

    System.Collections.Hashtable




NOTES



        See module manifest for required software versions and dependencies at: http://dfch.biz/biz/dfch/PS/System/Utilities/biz.dfch.PS.System.Utilities.psd1/

EXAMPLE1


    C:\PS># Effectively merges two hashtables and returns the returned hashtable.


    PS > $htLeft = @{};
    PS > $htLeft.key1 = 'value1-left';
    PS > $htLeft.key2 = 'value2-left';

    PS > $htRight = @{};
    PS > $htRight.key3 = 'value3-right';
    PS > $htRight.key4 = 'value4-right';

    PS > $result = Merge-Hashtable -Left $htLeft -Right $htRight;

    PS > $result
    Name Value
    ---- -----

    key1 value1-left
    key2 value2-left
    key3 value3-right
    key4 value4-right





EXAMPLE2


    C:\PS># Merges two hashtables and overwrites all keys from the Left hashtable with the values from the Right hashtable


    PS > $htLeft = @{};
    PS > $htLeft.key1 = 'value1-left';
    PS > $htLeft.key2 = 'value2-left';

    PS > $htRight = @{};
    PS > $htRight.key1 = 'value1-right';
    PS > $htRight.key3 = 'value3-right';
    PS > $htRight.key4 = 'value4-right';

    PS > $result = Merge-Hashtable -Left $htLeft -Right $htRight -Action OverwriteLeft;

    PS > $result
    Name Value
    ---- -----

    key1 value1-right
    key2 value2-left
    key3 value3-right
    key4 value4-right





EXAMPLE3


    C:\PS># Tries to merge two hashtables with duplicate keys. Result will be $null


    PS > $htLeft = @{};
    PS > $htLeft.key1 = 'value1-left';
    PS > $htLeft.key3 = 'value3-left';

    PS > $htRight = @{};
    PS > $htRight.key1 = 'value1-right';
    PS > $htRight.key2 = 'value2-right';

    PS > $result = Merge-Hashtable -Left $htLeft -Right $htRight -Action FailOnDuplicateKeys;

    PS > $result -eq $null
    True





EXAMPLE4


    C:\PS># Tries to merge two hashtables with duplicate keys. An exception will be thrown


    PS > $htLeft = @{};
    PS > $htLeft.key1 = 'value1-left';
    PS > $htLeft.key3 = 'value3-left';

    PS > $htRight = @{};
    PS > $htRight.key1 = 'value1-right';
    PS > $htRight.key2 = 'value2-right';

    PS > $result = Merge-Hashtable -Left $htLeft -Right $htRight -Action ThrowOnDuplicateKeys;

    Exception calling "Add" with "2" argument(s): "Item has already been added. Key in dictionary: 'key1'  Key being added: 'key1'"
    At .\Merge-Hashtable.ps1:152 char:4
    +             $result.Add($i.Name, $i.Value);
    +             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

        + CategoryInfo          : NotSpecified: (:) [], MethodInvocationException
        + FullyQualifiedErrorId : ArgumentException






RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/System/Utilities/Merge-Hashtable/
