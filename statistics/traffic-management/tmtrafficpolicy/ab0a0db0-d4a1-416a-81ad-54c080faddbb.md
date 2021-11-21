# Invoke-ADCGetTmtrafficpolicyStats

## SYNOPSIS
Get Traffic Management statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetTmtrafficpolicyStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetTmtrafficpolicyStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for TM traffic policy resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetTmtrafficpolicyStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetTmtrafficpolicyStats -GetAll
```

Get all tmtrafficpolicy data.

### EXAMPLE 3
```
Invoke-ADCGetTmtrafficpolicyStats -name <string>
```

Get tmtrafficpolicy object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetTmtrafficpolicyStats -Filter @{ 'name'='<value>' }
```

Get tmtrafficpolicy data with a filter.

## PARAMETERS

### -Name
The name of the TM traffic policy for which statistics will be displayed.
If not given statistics are shown for all policies.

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
Retrieve all tmtrafficpolicy object(s).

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
File Name : Invoke-ADCGetTmtrafficpolicyStats
Version   : v2111.2111
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/tm/tmtrafficpolicy/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

