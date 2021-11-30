# Invoke-ADCUnsetNtpparam

## SYNOPSIS
Unset NTP configuration Object.

## SYNTAX

```
Invoke-ADCUnsetNtpparam [[-authentication] <Boolean>] [[-trustedkey] <Boolean>] [[-autokeylogsec] <Boolean>]
 [[-revokelogsec] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for NTP parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetNtpparam
```

An example how to unset ntpparam configuration Object(s).

## PARAMETERS

### -authentication
Apply NTP authentication, which enables the NTP client (Citrix ADC) to verify that the server is in fact known and trusted. 
Possible values = YES, NO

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

### -trustedkey
Key identifiers that are trusted for server authentication with symmetric key cryptography in the keys file.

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

### -autokeylogsec
Autokey protocol requires the keys to be refreshed periodically.
This parameter specifies the interval between regenerations of new session keys.
In seconds, expressed as a power of 2.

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

### -revokelogsec
Interval between re-randomizations of the autokey seeds to prevent brute-force attacks on the autokey algorithms.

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
File Name : Invoke-ADCUnsetNtpparam
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ntp/ntpparam
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

