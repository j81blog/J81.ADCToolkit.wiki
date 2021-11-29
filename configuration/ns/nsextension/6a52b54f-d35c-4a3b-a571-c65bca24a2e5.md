# Invoke-ADCUpdateNsextension

## SYNOPSIS
Update NS configuration Object.

## SYNTAX

```
Invoke-ADCUpdateNsextension [-Name] <String> [[-Trace] <String>] [[-Tracefunctions] <String>]
 [[-Tracevariables] <String>] [[-Comment] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Extension resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateNsextension -name <string>
```

An example how to update nsextension configuration Object(s).

## PARAMETERS

### -Name
Name to assign to the extension object on the Citrix ADC.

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

### -Trace
Enables tracing to the NS log file of extension execution: 
off - turns off tracing (equivalent to unset ns extension \<extension-name\> -trace) 
calls - traces extension function calls with arguments and function returns with the first return value 
lines - traces the above plus line numbers for executed extension lines 
all - traces the above plus local variables changed by executed extension lines 
Note that the DEBUG log level must be enabled to see extension tracing. 
This can be done by set audit syslogParams -loglevel ALL or -loglevel DEBUG. 
Possible values = off, calls, lines, all

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tracefunctions
Comma-separated list of extension functions to trace.
By default, all extension functions are traced.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tracevariables
Comma-separated list of variables (in traced extension functions) to trace.
By default, all variables are traced.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Comment
Any comments to preserve information about the extension object.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created nsextension item.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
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
File Name : Invoke-ADCUpdateNsextension
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsextension/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

