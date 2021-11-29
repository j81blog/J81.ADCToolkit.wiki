# Invoke-ADCGetNsrunningconfig

## SYNOPSIS
Get NS configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNsrunningconfig [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetNsrunningconfig [-Withdefaults <Boolean>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for running configuration resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNsrunningconfig
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNsrunningconfig -GetAll
```

Get all nsrunningconfig data.

### EXAMPLE 3
```
Invoke-ADCGetNsrunningconfig -name <string>
```

Get nsrunningconfig object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetNsrunningconfig -Filter @{ 'name'='<value>' }
```

Get nsrunningconfig data with a filter.

## PARAMETERS

### -Withdefaults
Include default values of parameters that have not been explicitly configured.
If this argument is disabled, such parameters are not included.

```yaml
Type: Boolean
Parameter Sets: GetByArgument
Aliases:

Required: False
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
Retrieve all nsrunningconfig object(s).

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
File Name : Invoke-ADCGetNsrunningconfig
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsrunningconfig/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

