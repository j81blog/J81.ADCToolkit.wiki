# Invoke-ADCDeleteCmppolicylabel

## SYNOPSIS
Delete Compression configuration Object.

## SYNTAX

```
Invoke-ADCDeleteCmppolicylabel [-Labelname] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for compression policy label resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCDeleteCmppolicylabel -Labelname <string>
```

An example how to delete cmppolicylabel configuration Object(s).

## PARAMETERS

### -Labelname
Name of the HTTP compression policy label.
Must begin with a letter, number, or the underscore character (_).
Additional characters allowed, after the first character, are the hyphen (-), period (.) pound sign (#), space ( ), at sign (@), equals (=), and colon (:).
The name must be unique within the list of policy labels for compression policies.
Can be renamed after the policy label is created.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCDeleteCmppolicylabel
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cmp/cmppolicylabel/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

