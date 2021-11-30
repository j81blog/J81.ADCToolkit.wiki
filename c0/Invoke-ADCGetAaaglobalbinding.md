# Invoke-ADCGetAaaglobalbinding

## SYNOPSIS
Get AAA configuration object(s).

## SYNTAX

```
Invoke-ADCGetAaaglobalbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to aaaglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAaaglobalbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAaaglobalbinding -GetAll
```

Get all aaaglobal_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAaaglobalbinding -name <string>
```

Get aaaglobal_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetAaaglobalbinding -Filter @{ 'name'='<value>' }
```

Get aaaglobal_binding data with a filter.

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
Retrieve all aaaglobal_binding object(s).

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
File Name : Invoke-ADCGetAaaglobalbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/aaa/aaaglobal_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

