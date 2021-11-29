# Invoke-ADCGetResponderpolicycsvserverbinding

## SYNOPSIS
Get Responder configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetResponderpolicycsvserverbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetResponderpolicycsvserverbinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetResponderpolicycsvserverbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the csvserver that can be bound to responderpolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetResponderpolicycsvserverbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetResponderpolicycsvserverbinding -GetAll
```

Get all responderpolicy_csvserver_binding data.

### EXAMPLE 3
```
Invoke-ADCGetResponderpolicycsvserverbinding -Count
```

Get the number of responderpolicy_csvserver_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetResponderpolicycsvserverbinding -name <string>
```

Get responderpolicy_csvserver_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetResponderpolicycsvserverbinding -Filter @{ 'name'='<value>' }
```

Get responderpolicy_csvserver_binding data with a filter.

## PARAMETERS

### -Name
Name of the responder policy for which to display settings.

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
If specified, the count of the responderpolicy_csvserver_binding object(s) will be returned.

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
Retrieve all responderpolicy_csvserver_binding object(s).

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
File Name : Invoke-ADCGetResponderpolicycsvserverbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/responder/responderpolicy_csvserver_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

