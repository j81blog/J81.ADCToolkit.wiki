# Invoke-ADCUnsetAaaradiusparams

## SYNOPSIS
Unset AAA configuration Object.

## SYNTAX

```
Invoke-ADCUnsetAaaradiusparams [[-serverip] <Boolean>] [[-serverport] <Boolean>] [[-authtimeout] <Boolean>]
 [[-radnasip] <Boolean>] [[-radnasid] <Boolean>] [[-radvendorid] <Boolean>] [[-radattributetype] <Boolean>]
 [[-radgroupsprefix] <Boolean>] [[-radgroupseparator] <Boolean>] [[-passencoding] <Boolean>]
 [[-ipvendorid] <Boolean>] [[-ipattributetype] <Boolean>] [[-accounting] <Boolean>] [[-pwdvendorid] <Boolean>]
 [[-pwdattributetype] <Boolean>] [[-defaultauthenticationgroup] <Boolean>] [[-callingstationid] <Boolean>]
 [[-authservretry] <Boolean>] [[-authentication] <Boolean>] [[-tunnelendpointclientip] <Boolean>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for RADIUS parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetAaaradiusparams
```

An example how to unset aaaradiusparams configuration Object(s).

## PARAMETERS

### -serverip
IP address of your RADIUS server.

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

### -serverport
Port number on which the RADIUS server listens for connections.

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

### -authtimeout
Maximum number of seconds that the Citrix ADC waits for a response from the RADIUS server.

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

### -radnasip
Send the Citrix ADC IP (NSIP) address to the RADIUS server as the Network Access Server IP (NASIP) part of the Radius protocol. 
Possible values = ENABLED, DISABLED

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

### -radnasid
Send the Network Access Server ID (NASID) for your Citrix ADC to the RADIUS server as the nasid part of the Radius protocol.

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

### -radvendorid
Vendor ID for RADIUS group extraction.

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

### -radattributetype
Attribute type for RADIUS group extraction.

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

### -radgroupsprefix
Prefix string that precedes group names within a RADIUS attribute for RADIUS group extraction.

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

### -radgroupseparator
Group separator string that delimits group names within a RADIUS attribute for RADIUS group extraction.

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

### -passencoding
Enable password encoding in RADIUS packets that the Citrix ADC sends to the RADIUS server. 
Possible values = pap, chap, mschapv1, mschapv2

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

### -ipvendorid
Vendor ID attribute in the RADIUS response. 
If the attribute is not vendor-encoded, it is set to 0.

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

### -ipattributetype
IP attribute type in the RADIUS response.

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

### -accounting
Configure the RADIUS server state to accept or refuse accounting messages. 
Possible values = ON, OFF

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

### -pwdvendorid
Vendor ID of the password in the RADIUS response.
Used to extract the user password.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -pwdattributetype
Attribute type of the Vendor ID in the RADIUS response.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -defaultauthenticationgroup
This is the default group that is chosen when the authentication succeeds in addition to extracted groups.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -callingstationid
Send Calling-Station-ID of the client to the RADIUS server.
IP Address of the client is sent as its Calling-Station-ID. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -authservretry
Number of retry by the Citrix ADC before getting response from the RADIUS server.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -authentication
Configure the RADIUS server state to accept or refuse authentication messages. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tunnelendpointclientip
Send Tunnel Endpoint Client IP address to the RADIUS server. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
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
File Name : Invoke-ADCUnsetAaaradiusparams
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/aaa/aaaradiusparams
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

