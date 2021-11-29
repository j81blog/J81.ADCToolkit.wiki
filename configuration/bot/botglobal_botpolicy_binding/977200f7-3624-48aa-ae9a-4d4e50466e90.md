# Invoke-ADCGetBotglobalbotpolicybinding

## SYNOPSIS
Get Bot configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetBotglobalbotpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetBotglobalbotpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the botpolicy that can be bound to botglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetBotglobalbotpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetBotglobalbotpolicybinding -GetAll
```

Get all botglobal_botpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetBotglobalbotpolicybinding -Count
```

Get the number of botglobal_botpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetBotglobalbotpolicybinding -name <string>
```

Get botglobal_botpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetBotglobalbotpolicybinding -Filter @{ 'name'='<value>' }
```

Get botglobal_botpolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the botglobal_botpolicy_binding object(s) will be returned.

```yaml
Type: SwitchParameter
Parameter Sets: Count
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Filter
Specify a filter.
-Filter @{ 'name'='\<value\>' }

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: @{ }
Accept pipeline input: False
Accept wildcard characters: False
```

### -GetAll
Retrieve all botglobal_botpolicy_binding object(s).

```yaml
Type: SwitchParameter
Parameter Sets: GetAll
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCGetBotglobalbotpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/bot/botglobal_botpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

