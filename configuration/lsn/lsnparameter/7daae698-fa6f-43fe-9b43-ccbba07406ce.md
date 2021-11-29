# Invoke-ADCUnsetLsnparameter

## SYNOPSIS
Unset Lsn configuration Object.

## SYNTAX

```
Invoke-ADCUnsetLsnparameter [[-memlimit] <Boolean>] [[-sessionsync] <Boolean>]
 [[-subscrsessionremoval] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for LSN parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetLsnparameter
```

An example how to unset lsnparameter configuration Object(s).

## PARAMETERS

### -memlimit
Amount of Citrix ADC memory to reserve for the LSN feature, in multiples of 2MB. 
Note: If you later reduce the value of this parameter, the amount of active memory is not reduced.
Changing the configured memory limit can only increase the amount of active memory. 
This command is deprecated, use 'set extendedmemoryparam -memlimit' instead.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -sessionsync
Synchronize all LSN sessions with the secondary node in a high availability (HA) deployment (global synchronization).
After a failover, established TCP connections and UDP packet flows are kept active and resumed on the secondary node (new primary). 
The global session synchronization parameter and session synchronization parameters (group level) of all LSN groups are enabled by default. 
For a group, when both the global level and the group level LSN session synchronization parameters are enabled, the primary node synchronizes information of all LSN sessions related to this LSN group with the secondary node. 
Possible values = ENABLED, DISABLED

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

### -subscrsessionremoval
LSN global setting for controlling subscriber aware session removal, when this is enabled, when ever the subscriber info is deleted from subscriber database, sessions corresponding to that subscriber will be removed.
if this setting is disabled, subscriber sessions will be timed out as per the idle time out settings. 
Possible values = ENABLED, DISABLED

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
File Name : Invoke-ADCUnsetLsnparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsnparameter
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

