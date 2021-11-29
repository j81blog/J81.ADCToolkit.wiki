# Invoke-ADCGetSslvserverStats

## SYNOPSIS
Get SSL statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSslvserverStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetSslvserverStats [-Vservername <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for SSL virtual server resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSslvserverStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSslvserverStats -GetAll
```

Get all sslvserver data.

### EXAMPLE 3
```
Invoke-ADCGetSslvserverStats -name <string>
```

Get sslvserver object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetSslvserverStats -Filter @{ 'name'='<value>' }
```

Get sslvserver data with a filter.

## PARAMETERS

### -Vservername
Name of the SSL virtual server for which to show detailed statistics.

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
Retrieve all sslvserver object(s).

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
File Name : Invoke-ADCGetSslvserverStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/ssl/sslvserver/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

