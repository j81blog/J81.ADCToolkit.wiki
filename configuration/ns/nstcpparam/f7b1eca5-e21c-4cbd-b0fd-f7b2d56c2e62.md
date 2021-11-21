# Invoke-ADCGetNstcpparam

## SYNOPSIS
Get NS configuration object(s).

## SYNTAX

```
Invoke-ADCGetNstcpparam [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

## DESCRIPTION
Configuration for tcp parameters resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNstcpparam
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNstcpparam -GetAll
```

Get all nstcpparam data.

### EXAMPLE 3
```
Invoke-ADCGetNstcpparam -name <string>
```

Get nstcpparam object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetNstcpparam -Filter @{ 'name'='<value>' }
```

Get nstcpparam data with a filter.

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
Retrieve all nstcpparam object(s).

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
File Name : Invoke-ADCGetNstcpparam
Version   : v2111.2111
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nstcpparam/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

