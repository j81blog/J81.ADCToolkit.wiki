# Invoke-ADCUpdateNsdiameter

## SYNOPSIS
Update NS configuration Object.

## SYNTAX

```
Invoke-ADCUpdateNsdiameter [[-Identity] <String>] [[-Realm] <String>] [[-Serverclosepropagation] <String>]
 [[-Ownernode] <Double>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Diameter Parameters resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateNsdiameter
```

An example how to update nsdiameter configuration Object(s).

## PARAMETERS

### -Identity
DiameterIdentity to be used by NS.
DiameterIdentity is used to identify a Diameter node uniquely.
Before setting up diameter configuration, Citrix ADC (as a Diameter node) MUST be assigned a unique DiameterIdentity. 
example =\> 
set ns diameter -identity netscaler.com 
Now whenever Citrix ADC needs to use identity in diameter messages.
It will use 'netscaler.com' as Origin-Host AVP as defined in RFC3588 
.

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

### -Realm
Diameter Realm to be used by NS. 
example =\> 
set ns diameter -realm com 
Now whenever Citrix ADC system needs to use realm in diameter messages.
It will use 'com' as Origin-Realm AVP as defined in RFC3588 
.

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

### -Serverclosepropagation
when a Server connection goes down, whether to close the corresponding client connection if there were requests pending on the server. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ownernode
ID of the cluster node for which the diameter id is set, can be configured only through CLIP.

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

### -PassThru
Return details about the created nsdiameter item.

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
File Name : Invoke-ADCUpdateNsdiameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsdiameter/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

