---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCUpdateIcalatencyprofile

## SYNOPSIS
Update Ica configuration Object.

## SYNTAX

```
Invoke-ADCUpdateIcalatencyprofile [-Name] <String> [[-L7latencymonitoring] <String>]
 [[-L7latencythresholdfactor] <Double>] [[-L7latencywaittime] <Double>] [[-L7latencynotifyinterval] <Double>]
 [[-L7latencymaxnotifycount] <Double>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Profile for Latency monitoring resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateIcalatencyprofile -name <string>
```

An example how to update icalatencyprofile configuration Object(s).

## PARAMETERS

### -Name
Name for the ICA latencyprofile.
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and 
the hyphen (-), period (.) pound (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after the ICA latency profile is added.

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

### -L7latencymonitoring
Enable/Disable L7 Latency monitoring for L7 latency notifications. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -L7latencythresholdfactor
L7 Latency threshold factor.
This is the factor by which the active latency should be greater than the minimum observed value to determine that the latency is high and may need to be reported.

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

### -L7latencywaittime
L7 Latency Wait time.
This is the time for which the Citrix ADC waits after the threshold is exceeded before it sends out a Notification to the Insight Center.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -L7latencynotifyinterval
L7 Latency Notify Interval.
This is the interval at which the Citrix ADC sends out notifications to the Insight Center after the wait time has passed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -L7latencymaxnotifycount
L7 Latency Max notify Count.
This is the upper limit on the number of notifications sent to the Insight Center within an interval where the Latency is above the threshold.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created icalatencyprofile item.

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
File Name : Invoke-ADCUpdateIcalatencyprofile
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ica/icalatencyprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

