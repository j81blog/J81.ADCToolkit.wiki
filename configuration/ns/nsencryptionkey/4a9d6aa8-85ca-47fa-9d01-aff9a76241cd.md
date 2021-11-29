# Invoke-ADCDeleteNsencryptionkey

## SYNOPSIS
Delete NS configuration Object.

## SYNTAX

```
Invoke-ADCDeleteNsencryptionkey [-Name] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for encryption key resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCDeleteNsencryptionkey -Name <string>
```

An example how to delete nsencryptionkey configuration Object(s).

## PARAMETERS

### -Name
Key name.
This follows the same syntax rules as other expression entity names: 
It must begin with an alpha character (A-Z or a-z) or an underscore (_). 
The rest of the characters must be alpha, numeric (0-9) or underscores. 
It cannot be re or xp (reserved for regular and XPath expressions). 
It cannot be an expression reserved word (e.g.
SYS or HTTP). 
It cannot be used for an existing expression object (HTTP callout, patset, dataset, stringmap, or named expression).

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
File Name : Invoke-ADCDeleteNsencryptionkey
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsencryptionkey/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

