# Invoke-ADCGetCspolicycrvserverbinding

## SYNOPSIS
Get Content Switching configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetCspolicycrvserverbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetCspolicycrvserverbinding [-Policyname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetCspolicycrvserverbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the crvserver that can be bound to cspolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetCspolicycrvserverbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetCspolicycrvserverbinding -GetAll
```

Get all cspolicy_crvserver_binding data.

### EXAMPLE 3
```
Invoke-ADCGetCspolicycrvserverbinding -Count
```

Get the number of cspolicy_crvserver_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetCspolicycrvserverbinding -name <string>
```

Get cspolicy_crvserver_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetCspolicycrvserverbinding -Filter @{ 'name'='<value>' }
```

Get cspolicy_crvserver_binding data with a filter.

## PARAMETERS

### -Policyname
Name of the content switching policy to display.
If this parameter is omitted, details of all the policies are displayed.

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
If specified, the count of the cspolicy_crvserver_binding object(s) will be returned.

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
Retrieve all cspolicy_crvserver_binding object(s).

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
File Name : Invoke-ADCGetCspolicycrvserverbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cs/cspolicy_crvserver_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

