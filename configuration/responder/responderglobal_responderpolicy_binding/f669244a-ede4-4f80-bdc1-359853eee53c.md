# Invoke-ADCGetResponderglobalresponderpolicybinding

## SYNOPSIS
Get Responder configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetResponderglobalresponderpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetResponderglobalresponderpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the responderpolicy that can be bound to responderglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetResponderglobalresponderpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetResponderglobalresponderpolicybinding -GetAll
```

Get all responderglobal_responderpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetResponderglobalresponderpolicybinding -Count
```

Get the number of responderglobal_responderpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetResponderglobalresponderpolicybinding -name <string>
```

Get responderglobal_responderpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetResponderglobalresponderpolicybinding -Filter @{ 'name'='<value>' }
```

Get responderglobal_responderpolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the responderglobal_responderpolicy_binding object(s) will be returned.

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
Retrieve all responderglobal_responderpolicy_binding object(s).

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
File Name : Invoke-ADCGetResponderglobalresponderpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/responder/responderglobal_responderpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

