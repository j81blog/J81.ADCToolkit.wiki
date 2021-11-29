# Invoke-ADCUnsetSsldtlsprofile

## SYNOPSIS
Unset SSL configuration Object.

## SYNTAX

```
Invoke-ADCUnsetSsldtlsprofile [[-Name] <String>] [[-pmtudiscovery] <Boolean>] [[-maxrecordsize] <Boolean>]
 [[-maxretrytime] <Boolean>] [[-helloverifyrequest] <Boolean>] [[-terminatesession] <Boolean>]
 [[-maxpacketsize] <Boolean>] [[-maxholdqlen] <Boolean>] [[-maxbadmacignorecount] <Boolean>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for DTLS profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetSsldtlsprofile -name <string>
```

An example how to unset ssldtlsprofile configuration Object(s).

## PARAMETERS

### -Name
Name for the DTLS profile.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@),equals sign (=), and hyphen (-) characters.
Cannot be changed after the profile is created.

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

### -pmtudiscovery
Source for the maximum record size value.
If ENABLED, the value is taken from the PMTU table.
If DISABLED, the value is taken from the profile. 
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

### -maxrecordsize
Maximum size of records that can be sent if PMTU is disabled.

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

### -maxretrytime
Wait for the specified time, in seconds, before resending the request.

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

### -helloverifyrequest
Send a Hello Verify request to validate the client. 
Possible values = ENABLED, DISABLED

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

### -terminatesession
Terminate the session if the message authentication code (MAC) of the client and server do not match. 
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

### -maxpacketsize
Maximum number of packets to reassemble.
This value helps protect against a fragmented packet attack.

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

### -maxholdqlen
Maximum number of datagrams that can be queued at DTLS layer for processing.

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

### -maxbadmacignorecount
Maximum number of bad MAC errors to ignore for a connection prior disconnect.
Disabling parameter terminateSession terminates session immediately when bad MAC is detected in the connection.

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
File Name : Invoke-ADCUnsetSsldtlsprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/ssldtlsprofile
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

