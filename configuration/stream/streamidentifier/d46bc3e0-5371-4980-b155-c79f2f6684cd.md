# Invoke-ADCUnsetStreamidentifier

## SYNOPSIS
Unset Stream configuration Object.

## SYNTAX

```
Invoke-ADCUnsetStreamidentifier [[-Name] <String>] [[-selectorname] <Boolean>] [[-interval] <Boolean>]
 [[-samplecount] <Boolean>] [[-sort] <Boolean>] [[-snmptrap] <Boolean>] [[-appflowlog] <Boolean>]
 [[-trackackonlypackets] <Boolean>] [[-tracktransactions] <Boolean>] [[-maxtransactionthreshold] <Boolean>]
 [[-mintransactionthreshold] <Boolean>] [[-acceptancethreshold] <Boolean>] [[-breachthreshold] <Boolean>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for identifier resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetStreamidentifier -name <string>
```

An example how to unset streamidentifier configuration Object(s).

## PARAMETERS

### -Name
The name of stream identifier.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -selectorname
Name of the selector to use with the stream identifier.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -interval
Number of minutes of data to use when calculating session statistics (number of requests, bandwidth, and response times).
The interval is a moving window that keeps the most recently collected data.
Older data is discarded at regular intervals.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -samplecount
Size of the sample from which to select a request for evaluation.
The smaller the sample count, the more accurate is the statistical data.
To evaluate all requests, set the sample count to 1.
However, such a low setting can result in excessive consumption of memory and processing resources.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -sort
Sort stored records by the specified statistics column, in descending order.
Performed during data collection, the sorting enables real-time data evaluation through Citrix ADC policies (for example, compression and caching policies) that use functions such as IS_TOP(n). 
Possible values = REQUESTS, CONNECTIONS, RESPTIME, BANDWIDTH, RESPTIME_BREACHES, NONE

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -snmptrap
Enable/disable SNMP trap for stream identifier. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -appflowlog
Enable/disable Appflow logging for stream identifier. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -trackackonlypackets
Track ack only packets as well.
This setting is applicable only when packet rate limiting is being used. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tracktransactions
Track transactions exceeding configured threshold.
Transaction tracking can be enabled for following metric: ResponseTime. 
By default transaction tracking is disabled. 
Possible values = RESPTIME, NONE

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -maxtransactionthreshold
Maximum per transcation value of metric.
Metric to be tracked is specified by tracktransactions attribute.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -mintransactionthreshold
Minimum per transcation value of metric.
Metric to be tracked is specified by tracktransactions attribute.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -acceptancethreshold
Non-Breaching transactions to Total transactions threshold expressed in percent. 
Maximum of 6 decimal places is supported.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -breachthreshold
Breaching transactions threshold calculated over interval.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCUnsetStreamidentifier
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/stream/streamidentifier
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

