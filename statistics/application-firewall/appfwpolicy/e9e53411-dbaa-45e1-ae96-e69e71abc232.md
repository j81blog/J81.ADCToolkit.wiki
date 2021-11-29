# Invoke-ADCGetAppfwpolicyStats

## SYNOPSIS
Get Application Firewall statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAppfwpolicyStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAppfwpolicyStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for application firewall policy resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAppfwpolicyStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAppfwpolicyStats -GetAll
```

Get all appfwpolicy data.

### EXAMPLE 3
```
Invoke-ADCGetAppfwpolicyStats -name <string>
```

Get appfwpolicy object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetAppfwpolicyStats -Filter @{ 'name'='<value>' }
```

Get appfwpolicy data with a filter.

## PARAMETERS

### -Name
Name of the application firewall policy.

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
Retrieve all appfwpolicy object(s).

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
File Name : Invoke-ADCGetAppfwpolicyStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/appfw/appfwpolicy/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

