# Invoke-ADCGetDnsglobaldnspolicybinding

## SYNOPSIS
Get Domain Name Service configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetDnsglobaldnspolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetDnsglobaldnspolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the dnspolicy that can be bound to dnsglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetDnsglobaldnspolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetDnsglobaldnspolicybinding -GetAll
```

Get all dnsglobal_dnspolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetDnsglobaldnspolicybinding -Count
```

Get the number of dnsglobal_dnspolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetDnsglobaldnspolicybinding -name <string>
```

Get dnsglobal_dnspolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetDnsglobaldnspolicybinding -Filter @{ 'name'='<value>' }
```

Get dnsglobal_dnspolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the dnsglobal_dnspolicy_binding object(s) will be returned.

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
Retrieve all dnsglobal_dnspolicy_binding object(s).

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
File Name : Invoke-ADCGetDnsglobaldnspolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/dns/dnsglobal_dnspolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

