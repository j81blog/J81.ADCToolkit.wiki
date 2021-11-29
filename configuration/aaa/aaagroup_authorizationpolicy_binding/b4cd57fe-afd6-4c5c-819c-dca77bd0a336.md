# Invoke-ADCGetAaagroupauthorizationpolicybinding

## SYNOPSIS
Get AAA configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAaagroupauthorizationpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAaagroupauthorizationpolicybinding [-Groupname <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetAaagroupauthorizationpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the authorizationpolicy that can be bound to aaagroup.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAaagroupauthorizationpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAaagroupauthorizationpolicybinding -GetAll
```

Get all aaagroup_authorizationpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAaagroupauthorizationpolicybinding -Count
```

Get the number of aaagroup_authorizationpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetAaagroupauthorizationpolicybinding -name <string>
```

Get aaagroup_authorizationpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetAaagroupauthorizationpolicybinding -Filter @{ 'name'='<value>' }
```

Get aaagroup_authorizationpolicy_binding data with a filter.

## PARAMETERS

### -Groupname
Name of the group that you are binding.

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
If specified, the count of the aaagroup_authorizationpolicy_binding object(s) will be returned.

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
Retrieve all aaagroup_authorizationpolicy_binding object(s).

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
File Name : Invoke-ADCGetAaagroupauthorizationpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/aaa/aaagroup_authorizationpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

