# Invoke-ADCUnsetFilterhtmlinjectionparameter

## SYNOPSIS
Unset Filter configuration Object.

## SYNTAX

```
Invoke-ADCUnsetFilterhtmlinjectionparameter [[-rate] <Boolean>] [[-frequency] <Boolean>] [[-strict] <Boolean>]
 [[-htmlsearchlen] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for HTML injection parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetFilterhtmlinjectionparameter
```

An example how to unset filterhtmlinjectionparameter configuration Object(s).

## PARAMETERS

### -rate
For a rate of x, HTML injection is done for 1 out of x policy matches.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -frequency
For a frequency of x, HTML injection is done at least once per x milliseconds.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -strict
Searching for \<html\> tag.
If this parameter is enabled, HTML injection does not insert the prebody or postbody content unless the \<html\> tag is found. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -htmlsearchlen
Number of characters, in the HTTP body, in which to search for the \<html\> tag if strict mode is set.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: False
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
File Name : Invoke-ADCUnsetFilterhtmlinjectionparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/filter/filterhtmlinjectionparameter.md
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

