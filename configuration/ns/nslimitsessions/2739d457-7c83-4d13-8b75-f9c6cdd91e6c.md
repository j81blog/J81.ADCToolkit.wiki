# Invoke-ADCGetNslimitsessions

## SYNOPSIS
Get NS configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNslimitsessions [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetNslimitsessions [-Limitidentifier <String>] [-Detail <Boolean>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for limit sessions resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNslimitsessions
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNslimitsessions -GetAll
```

Get all nslimitsessions data.

### EXAMPLE 3
```
Invoke-ADCGetNslimitsessions -Count
```

Get the number of nslimitsessions objects.

### EXAMPLE 4
```
Invoke-ADCGetNslimitsessions -name <string>
```

Get nslimitsessions object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetNslimitsessions -Filter @{ 'name'='<value>' }
```

Get nslimitsessions data with a filter.

## PARAMETERS

### -Limitidentifier
Name of the rate limit identifier for which to display the sessions.

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Detail
Show the individual hash values.

```yaml
Type: Boolean
Parameter Sets: GetByArgument
Aliases:

Required: False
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
Retrieve all nslimitsessions object(s).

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

### -ViewSummary
When specified, only a summary of information is returned.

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
File Name : Invoke-ADCGetNslimitsessions
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nslimitsessions/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

