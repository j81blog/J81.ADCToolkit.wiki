# Invoke-ADCGetSpilloverpolicygslbvserverbinding

## SYNOPSIS
Get Spillover configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSpilloverpolicygslbvserverbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetSpilloverpolicygslbvserverbinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetSpilloverpolicygslbvserverbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the gslbvserver that can be bound to spilloverpolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSpilloverpolicygslbvserverbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSpilloverpolicygslbvserverbinding -GetAll
```

Get all spilloverpolicy_gslbvserver_binding data.

### EXAMPLE 3
```
Invoke-ADCGetSpilloverpolicygslbvserverbinding -Count
```

Get the number of spilloverpolicy_gslbvserver_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetSpilloverpolicygslbvserverbinding -name <string>
```

Get spilloverpolicy_gslbvserver_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetSpilloverpolicygslbvserverbinding -Filter @{ 'name'='<value>' }
```

Get spilloverpolicy_gslbvserver_binding data with a filter.

## PARAMETERS

### -Name
Name of the spillover policy.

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
If specified, the count of the spilloverpolicy_gslbvserver_binding object(s) will be returned.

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
Retrieve all spilloverpolicy_gslbvserver_binding object(s).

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
File Name : Invoke-ADCGetSpilloverpolicygslbvserverbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/spillover/spilloverpolicy_gslbvserver_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

