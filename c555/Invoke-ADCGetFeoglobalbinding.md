# Invoke-ADCGetFeoglobalbinding

## SYNOPSIS
Get Front configuration object(s).

## SYNTAX

```
Invoke-ADCGetFeoglobalbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to feoglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetFeoglobalbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetFeoglobalbinding -GetAll
```

Get all feoglobal_binding data.

### EXAMPLE 3
```
Invoke-ADCGetFeoglobalbinding -name <string>
```

Get feoglobal_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetFeoglobalbinding -Filter @{ 'name'='<value>' }
```

Get feoglobal_binding data with a filter.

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
Retrieve all feoglobal_binding object(s).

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
File Name : Invoke-ADCGetFeoglobalbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/feo/feoglobal_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

