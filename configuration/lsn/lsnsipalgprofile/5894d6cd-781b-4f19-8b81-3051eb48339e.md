# Invoke-ADCUnsetLsnsipalgprofile

## SYNOPSIS
Unset Lsn configuration Object.

## SYNTAX

```
Invoke-ADCUnsetLsnsipalgprofile [[-Sipalgprofilename] <String>] [[-datasessionidletimeout] <Boolean>]
 [[-sipsessiontimeout] <Boolean>] [[-registrationtimeout] <Boolean>] [[-sipsrcportrange] <Boolean>]
 [[-sipdstportrange] <Boolean>] [[-openregisterpinhole] <Boolean>] [[-opencontactpinhole] <Boolean>]
 [[-openviapinhole] <Boolean>] [[-openrecordroutepinhole] <Boolean>] [[-siptransportprotocol] <Boolean>]
 [[-openroutepinhole] <Boolean>] [[-rport] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for LSN SIPALG Profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetLsnsipalgprofile -sipalgprofilename <string>
```

An example how to unset lsnsipalgprofile configuration Object(s).

## PARAMETERS

### -Sipalgprofilename
The name of the SIPALG Profile.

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

### -datasessionidletimeout
Idle timeout for the data channel sessions in seconds.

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

### -sipsessiontimeout
SIP control channel session timeout in seconds.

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

### -registrationtimeout
SIP registration timeout in seconds.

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

### -sipsrcportrange
Source port range for SIP_UDP and SIP_TCP.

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

### -sipdstportrange
Destination port range for SIP_UDP and SIP_TCP.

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

### -openregisterpinhole
ENABLE/DISABLE RegisterPinhole creation. 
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

### -opencontactpinhole
ENABLE/DISABLE ContactPinhole creation. 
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

### -openviapinhole
ENABLE/DISABLE ViaPinhole creation. 
Possible values = ENABLED, DISABLED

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

### -openrecordroutepinhole
ENABLE/DISABLE RecordRoutePinhole creation. 
Possible values = ENABLED, DISABLED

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

### -siptransportprotocol
SIP ALG Profile transport protocol type. 
Possible values = TCP, UDP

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

### -openroutepinhole
ENABLE/DISABLE RoutePinhole creation. 
Possible values = ENABLED, DISABLED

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

### -rport
ENABLE/DISABLE rport. 
Possible values = ENABLED, DISABLED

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
File Name : Invoke-ADCUnsetLsnsipalgprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsnsipalgprofile
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

