# Invoke-ADCUnsetNsvariable

## SYNOPSIS
Unset NS configuration Object.

## SYNTAX

```
Invoke-ADCUnsetNsvariable [[-Name] <String>] [[-iffull] <Boolean>] [[-ifvaluetoobig] <Boolean>]
 [[-ifnovalue] <Boolean>] [[-init] <Boolean>] [[-expires] <Boolean>] [[-comment] <Boolean>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for variable resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetNsvariable -name <string>
```

An example how to unset nsvariable configuration Object(s).

## PARAMETERS

### -Name
Variable name.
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

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -iffull
Action to perform if an assignment to a map exceeds its configured max-entries: 
lru - (default) reuse the least recently used entry in the map. 
undef - force the assignment to return an undefined (Undef) result to the policy executing the assignment. 
Possible values = undef, lru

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

### -ifvaluetoobig
Action to perform if an value is assigned to a text variable that exceeds its configured max-size, 
or if a key is used that exceeds its configured max-size: 
truncate - (default) truncate the text string to the first max-size bytes and proceed. 
undef - force the assignment or expression evaluation to return an undefined (Undef) result to the policy executing the assignment or expression. 
Possible values = undef, truncate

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

### -ifnovalue
Action to perform if on a variable reference in an expression if the variable is single-valued and uninitialized 
or if the variable is a map and there is no value for the specified key: 
init - (default) initialize the single-value variable, or create a map entry for the key and the initial value, 
using the -init value or its default. 
undef - force the expression evaluation to return an undefined (Undef) result to the policy executing the expression. 
Possible values = undef, init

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

### -init
Initialization value for this variable, to which a singleton variable or map entry will be set if it is referenced before an assignment action has assigned it a value.
If the singleton variable or map entry already has been assigned a value, setting this parameter will have no effect on that variable value.
Default: 0 for ulong, NULL for text.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -expires
Value expiration in seconds.
If the value is not referenced within the expiration period it will be deleted.
0 (the default) means no expiration.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -comment
Comments associated with this variable.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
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
File Name : Invoke-ADCUnsetNsvariable
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsvariable
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

