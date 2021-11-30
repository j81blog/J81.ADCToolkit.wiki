# Invoke-ADCGetFilterpolicycrvserverbinding

## SYNOPSIS
Get Filter configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetFilterpolicycrvserverbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetFilterpolicycrvserverbinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetFilterpolicycrvserverbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the crvserver that can be bound to filterpolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetFilterpolicycrvserverbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetFilterpolicycrvserverbinding -GetAll
```

Get all filterpolicy_crvserver_binding data.

### EXAMPLE 3
```
Invoke-ADCGetFilterpolicycrvserverbinding -Count
```

Get the number of filterpolicy_crvserver_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetFilterpolicycrvserverbinding -name <string>
```

Get filterpolicy_crvserver_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetFilterpolicycrvserverbinding -Filter @{ 'name'='<value>' }
```

Get filterpolicy_crvserver_binding data with a filter.

## PARAMETERS

### -Name
Name of the filter policy to be displayed.
If a name is not provided, information about all the filter policies is shown.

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
If specified, the count of the filterpolicy_crvserver_binding object(s) will be returned.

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
Retrieve all filterpolicy_crvserver_binding object(s).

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
File Name : Invoke-ADCGetFilterpolicycrvserverbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/filter/filterpolicy_crvserver_binding.md/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

