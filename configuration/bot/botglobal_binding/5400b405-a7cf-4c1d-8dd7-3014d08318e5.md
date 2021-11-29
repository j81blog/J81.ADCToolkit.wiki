# Invoke-ADCGetBotglobalbinding

## SYNOPSIS
Get Bot configuration object(s).

## SYNTAX

```
Invoke-ADCGetBotglobalbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to botglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetBotglobalbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetBotglobalbinding -GetAll
```

Get all botglobal_binding data.

### EXAMPLE 3
```
Invoke-ADCGetBotglobalbinding -name <string>
```

Get botglobal_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetBotglobalbinding -Filter @{ 'name'='<value>' }
```

Get botglobal_binding data with a filter.

## PARAMETERS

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
Retrieve all botglobal_binding object(s).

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCGetBotglobalbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/bot/botglobal_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

