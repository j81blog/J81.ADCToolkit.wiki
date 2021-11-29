# Invoke-ADCGetStreamidentifierstreamsessionbinding

## SYNOPSIS
Get Stream configuration object(s).

## SYNTAX

```
Invoke-ADCGetStreamidentifierstreamsessionbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the streamsession that can be bound to streamidentifier.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetStreamidentifierstreamsessionbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetStreamidentifierstreamsessionbinding -GetAll
```

Get all streamidentifier_streamsession_binding data.

### EXAMPLE 3
```
Invoke-ADCGetStreamidentifierstreamsessionbinding -Count
```

Get the number of streamidentifier_streamsession_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetStreamidentifierstreamsessionbinding -name <string>
```

Get streamidentifier_streamsession_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetStreamidentifierstreamsessionbinding -Filter @{ 'name'='<value>' }
```

Get streamidentifier_streamsession_binding data with a filter.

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
Retrieve all streamidentifier_streamsession_binding object(s).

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
File Name : Invoke-ADCGetStreamidentifierstreamsessionbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/stream/streamidentifier_streamsession_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

