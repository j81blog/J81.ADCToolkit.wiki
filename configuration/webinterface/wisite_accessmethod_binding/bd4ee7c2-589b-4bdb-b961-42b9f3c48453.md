# Invoke-ADCGetWisiteaccessmethodbinding

## SYNOPSIS
Get WebInterface configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetWisiteaccessmethodbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetWisiteaccessmethodbinding [-Sitepath <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetWisiteaccessmethodbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the accessmethod that can be bound to wisite.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetWisiteaccessmethodbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetWisiteaccessmethodbinding -GetAll
```

Get all wisite_accessmethod_binding data.

### EXAMPLE 3
```
Invoke-ADCGetWisiteaccessmethodbinding -Count
```

Get the number of wisite_accessmethod_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetWisiteaccessmethodbinding -name <string>
```

Get wisite_accessmethod_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetWisiteaccessmethodbinding -Filter @{ 'name'='<value>' }
```

Get wisite_accessmethod_binding data with a filter.

## PARAMETERS

### -Sitepath
Path to the Web Interface site.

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
If specified, the count of the wisite_accessmethod_binding object(s) will be returned.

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
Retrieve all wisite_accessmethod_binding object(s).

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
File Name : Invoke-ADCGetWisiteaccessmethodbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/wi/wisite_accessmethod_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

