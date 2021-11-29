# Invoke-ADCGetGslbsyncstatus

## SYNOPSIS
Get Global Server Load Balancing configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetGslbsyncstatus [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetGslbsyncstatus [-Summary <Boolean>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for sync status resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetGslbsyncstatus
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetGslbsyncstatus -GetAll
```

Get all gslbsyncstatus data.

### EXAMPLE 3
```
Invoke-ADCGetGslbsyncstatus -name <string>
```

Get gslbsyncstatus object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetGslbsyncstatus -Filter @{ 'name'='<value>' }
```

Get gslbsyncstatus data with a filter.

## PARAMETERS

### -Summary
sync status summary to be displayed in one line (Success/Failure), in case of Failure stating reason for failure.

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
Retrieve all gslbsyncstatus object(s).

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
File Name : Invoke-ADCGetGslbsyncstatus
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/gslb/gslbsyncstatus/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

