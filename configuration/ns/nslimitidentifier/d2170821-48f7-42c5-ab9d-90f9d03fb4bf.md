# Invoke-ADCUpdateNslimitidentifier

## SYNOPSIS
Update NS configuration Object.

## SYNTAX

```
Invoke-ADCUpdateNslimitidentifier [-Limitidentifier] <String> [[-Threshold] <Double>] [[-Timeslice] <Double>]
 [[-Mode] <String>] [[-Limittype] <String>] [[-Selectorname] <String>] [[-Maxbandwidth] <Double>]
 [[-Trapsintimeslice] <Double>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for limit Indetifier resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateNslimitidentifier -limitidentifier <string>
```

An example how to update nslimitidentifier configuration Object(s).

## PARAMETERS

### -Limitidentifier
Name for a rate limit identifier.
Must begin with an ASCII letter or underscore (_) character, and must consist only of ASCII alphanumeric or underscore characters.
Reserved words must not be used.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Threshold
Maximum number of requests that are allowed in the given timeslice when requests (mode is set as REQUEST_RATE) are tracked per timeslice. 
When connections (mode is set as CONNECTION) are tracked, it is the total number of connections that would be let through.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Timeslice
Time interval, in milliseconds, specified in multiples of 10, during which requests are tracked to check if they cross the threshold.
This argument is needed only when the mode is set to REQUEST_RATE.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Mode
Defines the type of traffic to be tracked. 
* REQUEST_RATE - Tracks requests/timeslice. 
* CONNECTION - Tracks active transactions. 
Examples 
1.
To permit 20 requests in 10 ms and 2 traps in 10 ms: 
add limitidentifier limit_req -mode request_rate -limitType smooth -timeslice 1000 -Threshold 2000 -trapsInTimeSlice 200 
2.
To permit 50 requests in 10 ms: 
set limitidentifier limit_req -mode request_rate -timeslice 1000 -Threshold 5000 -limitType smooth 
3.
To permit 1 request in 40 ms: 
set limitidentifier limit_req -mode request_rate -timeslice 2000 -Threshold 50 -limitType smooth 
4.
To permit 1 request in 200 ms and 1 trap in 130 ms: 
set limitidentifier limit_req -mode request_rate -timeslice 1000 -Threshold 5 -limitType smooth -trapsInTimeSlice 8 
5.
To permit 5000 requests in 1000 ms and 200 traps in 1000 ms: 
set limitidentifier limit_req -mode request_rate -timeslice 1000 -Threshold 5000 -limitType BURSTY. 
Possible values = CONNECTION, REQUEST_RATE, NONE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Limittype
Smooth or bursty request type. 
* SMOOTH - When you want the permitted number of requests in a given interval of time to be spread evenly across the timeslice 
* BURSTY - When you want the permitted number of requests to exhaust the quota anytime within the timeslice. 
This argument is needed only when the mode is set to REQUEST_RATE. 
Possible values = BURSTY, SMOOTH

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Selectorname
Name of the rate limit selector.
If this argument is NULL, rate limiting will be applied on all traffic received by the virtual server or the Citrix ADC (depending on whether the limit identifier is bound to a virtual server or globally) without any filtering.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Maxbandwidth
Maximum bandwidth permitted, in kbps.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Trapsintimeslice
Number of traps to be sent in the timeslice configured.
A value of 0 indicates that traps are disabled.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created nslimitidentifier item.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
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
File Name : Invoke-ADCUpdateNslimitidentifier
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nslimitidentifier/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

