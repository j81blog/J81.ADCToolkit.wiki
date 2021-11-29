# Invoke-ADCGetNsappflowparam

## SYNOPSIS
Get NS configuration object(s).

## SYNTAX

```
Invoke-ADCGetNsappflowparam [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

## DESCRIPTION
Configuration for appflowParam resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNsappflowparam
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNsappflowparam -GetAll
```

Get all nsappflowparam data.

### EXAMPLE 3
```
Invoke-ADCGetNsappflowparam -name <string>
```

Get nsappflowparam object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetNsappflowparam -Filter @{ 'name'='<value>' }
```

Get nsappflowparam data with a filter.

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
Retrieve all nsappflowparam object(s).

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
File Name : Invoke-ADCGetNsappflowparam
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsappflowparam/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

