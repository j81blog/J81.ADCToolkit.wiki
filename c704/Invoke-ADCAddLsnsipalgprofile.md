# Invoke-ADCAddLsnsipalgprofile

## SYNOPSIS
Add Lsn configuration Object.

## SYNTAX

```
Invoke-ADCAddLsnsipalgprofile [-Sipalgprofilename] <String> [[-Datasessionidletimeout] <Double>]
 [[-Sipsessiontimeout] <Double>] [[-Registrationtimeout] <Double>] [[-Sipsrcportrange] <String>]
 [[-Sipdstportrange] <String>] [[-Openregisterpinhole] <String>] [[-Opencontactpinhole] <String>]
 [[-Openviapinhole] <String>] [[-Openrecordroutepinhole] <String>] [-Siptransportprotocol] <String>
 [[-Openroutepinhole] <String>] [[-Rport] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for LSN SIPALG Profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddLsnsipalgprofile -sipalgprofilename <string> -siptransportprotocol <string>
```

An example how to add lsnsipalgprofile configuration Object(s).

## PARAMETERS

### -Sipalgprofilename
The name of the SIPALG Profile.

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

### -Datasessionidletimeout
Idle timeout for the data channel sessions in seconds.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 120
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sipsessiontimeout
SIP control channel session timeout in seconds.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 600
Accept pipeline input: False
Accept wildcard characters: False
```

### -Registrationtimeout
SIP registration timeout in seconds.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 60
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sipsrcportrange
Source port range for SIP_UDP and SIP_TCP.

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

### -Sipdstportrange
Destination port range for SIP_UDP and SIP_TCP.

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

### -Openregisterpinhole
ENABLE/DISABLE RegisterPinhole creation. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Opencontactpinhole
ENABLE/DISABLE ContactPinhole creation. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Openviapinhole
ENABLE/DISABLE ViaPinhole creation. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Openrecordroutepinhole
ENABLE/DISABLE RecordRoutePinhole creation. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Siptransportprotocol
SIP ALG Profile transport protocol type. 
Possible values = TCP, UDP

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 12
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Openroutepinhole
ENABLE/DISABLE RoutePinhole creation. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rport
ENABLE/DISABLE rport. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created lsnsipalgprofile item.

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
File Name : Invoke-ADCAddLsnsipalgprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsnsipalgprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

