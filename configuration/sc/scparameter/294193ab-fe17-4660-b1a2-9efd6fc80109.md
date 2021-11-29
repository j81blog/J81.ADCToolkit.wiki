# Invoke-ADCGetScparameter

## SYNOPSIS
Get Sure Connect configuration object(s).

## SYNTAX

```
Invoke-ADCGetScparameter [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

## DESCRIPTION
Configuration for SC parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetScparameter
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetScparameter -GetAll
```

Get all scparameter data.

### EXAMPLE 3
```
Invoke-ADCGetScparameter -name <string>
```

Get scparameter object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetScparameter -Filter @{ 'name'='<value>' }
```

Get scparameter data with a filter.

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
Retrieve all scparameter object(s).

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
File Name : Invoke-ADCGetScparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/sc/scparameter.md/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

