# Invoke-ADCGetPolicystringmapbinding

## SYNOPSIS
Get Policy configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetPolicystringmapbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetPolicystringmapbinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to policystringmap.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetPolicystringmapbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetPolicystringmapbinding -GetAll
```

Get all policystringmap_binding data.

### EXAMPLE 3
```
Invoke-ADCGetPolicystringmapbinding -name <string>
```

Get policystringmap_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetPolicystringmapbinding -Filter @{ 'name'='<value>' }
```

Get policystringmap_binding data with a filter.

## PARAMETERS

### -Name
Name of the string map to display.
If a name is not provided, a list of all the configured string maps is shown.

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
Retrieve all policystringmap_binding object(s).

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
File Name : Invoke-ADCGetPolicystringmapbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/policy/policystringmap_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

