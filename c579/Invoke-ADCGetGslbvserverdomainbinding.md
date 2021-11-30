# Invoke-ADCGetGslbvserverdomainbinding

## SYNOPSIS
Get Global Server Load Balancing configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetGslbvserverdomainbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetGslbvserverdomainbinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetGslbvserverdomainbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the domain that can be bound to gslbvserver.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetGslbvserverdomainbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetGslbvserverdomainbinding -GetAll
```

Get all gslbvserver_domain_binding data.

### EXAMPLE 3
```
Invoke-ADCGetGslbvserverdomainbinding -Count
```

Get the number of gslbvserver_domain_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetGslbvserverdomainbinding -name <string>
```

Get gslbvserver_domain_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetGslbvserverdomainbinding -Filter @{ 'name'='<value>' }
```

Get gslbvserver_domain_binding data with a filter.

## PARAMETERS

### -Name
Name of the virtual server on which to perform the binding operation.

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
If specified, the count of the gslbvserver_domain_binding object(s) will be returned.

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
Retrieve all gslbvserver_domain_binding object(s).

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
File Name : Invoke-ADCGetGslbvserverdomainbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/gslb/gslbvserver_domain_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

