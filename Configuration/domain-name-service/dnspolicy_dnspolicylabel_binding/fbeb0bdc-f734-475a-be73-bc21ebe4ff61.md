---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCGetDnspolicydnspolicylabelbinding

## SYNOPSIS
Get Domain Name Service configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetDnspolicydnspolicylabelbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetDnspolicydnspolicylabelbinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetDnspolicydnspolicylabelbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the dnspolicylabel that can be bound to dnspolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetDnspolicydnspolicylabelbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetDnspolicydnspolicylabelbinding -GetAll
```

Get all dnspolicy_dnspolicylabel_binding data.

### EXAMPLE 3
```
Invoke-ADCGetDnspolicydnspolicylabelbinding -Count
```

Get the number of dnspolicy_dnspolicylabel_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetDnspolicydnspolicylabelbinding -name <string>
```

Get dnspolicy_dnspolicylabel_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetDnspolicydnspolicylabelbinding -Filter @{ 'name'='<value>' }
```

Get dnspolicy_dnspolicylabel_binding data with a filter.

## PARAMETERS

### -Name
Name of the DNS policy.

```yaml
Type: String
Parameter Sets: GetByResource
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Count
If specified, the count of the dnspolicy_dnspolicylabel_binding object(s) will be returned.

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
Retrieve all dnspolicy_dnspolicylabel_binding object(s).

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
File Name : Invoke-ADCGetDnspolicydnspolicylabelbinding
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/dns/dnspolicy_dnspolicylabel_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

