# Invoke-ADCUpdateAppqoeparameter

## SYNOPSIS
Update Appqoe configuration Object.

## SYNTAX

```
Invoke-ADCUpdateAppqoeparameter [[-Sessionlife] <Double>] [[-Avgwaitingclient] <Double>]
 [[-Maxaltrespbandwidth] <Double>] [[-Dosattackthresh] <Double>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for QOS parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateAppqoeparameter
```

An example how to update appqoeparameter configuration Object(s).

## PARAMETERS

### -Sessionlife
Time, in seconds, between the first time and the next time the AppQoE alternative content window is displayed.
The alternative content window is displayed only once during a session for the same browser accessing a configured URL, so this parameter determines the length of a session.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Avgwaitingclient
average number of client connections, that can sit in service waiting queue.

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

### -Maxaltrespbandwidth
maximum bandwidth which will determine whether to send alternate content response.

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

### -Dosattackthresh
average number of client connection that can queue up on vserver level without triggering DoS mitigation module.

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
File Name : Invoke-ADCUpdateAppqoeparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appqoe/appqoeparameter/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

