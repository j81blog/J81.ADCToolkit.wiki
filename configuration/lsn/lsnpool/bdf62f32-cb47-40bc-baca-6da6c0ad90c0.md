# Invoke-ADCUpdateLsnpool

## SYNOPSIS
Update Lsn configuration Object.

## SYNTAX

```
Invoke-ADCUpdateLsnpool [-Poolname] <String> [[-Portrealloctimeout] <Double>] [[-Maxportrealloctmq] <Double>]
 [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for LSN pool resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateLsnpool -poolname <string>
```

An example how to update lsnpool configuration Object(s).

## PARAMETERS

### -Poolname
Name for the LSN pool.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the LSN pool is created.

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

### -Portrealloctimeout
The waiting time, in seconds, between deallocating LSN NAT ports (when an LSN mapping is removed) and reallocating them for a new LSN session.
This parameter is necessary in order to prevent collisions between old and new mappings and sessions.
It ensures that all established sessions are broken instead of redirected to a different subscriber.
This is not applicable for ports used in: 
* Deterministic NAT 
* Address-Dependent filtering and Address-Port-Dependent filtering 
* Dynamic NAT with port block allocation 
In these cases, ports are immediately reallocated.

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

### -Maxportrealloctmq
Maximum number of ports for which the port reallocation timeout applies for each NAT IP address.
In other words, the maximum deallocated-port queue size for which the reallocation timeout applies for each NAT IP address. 
When the queue size is full, the next port deallocated is reallocated immediately for a new LSN session.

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

### -PassThru
Return details about the created lsnpool item.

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
File Name : Invoke-ADCUpdateLsnpool
Version   : v2111.2111
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsnpool/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

