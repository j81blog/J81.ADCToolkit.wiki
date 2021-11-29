# Invoke-ADCUnsetAuthenticationradiusaction

## SYNOPSIS
Unset Authentication configuration Object.

## SYNTAX

```
Invoke-ADCUnsetAuthenticationradiusaction [[-Name] <String>] [[-serverport] <Boolean>]
 [[-authtimeout] <Boolean>] [[-radnasip] <Boolean>] [[-radnasid] <Boolean>] [[-radvendorid] <Boolean>]
 [[-radattributetype] <Boolean>] [[-radgroupsprefix] <Boolean>] [[-radgroupseparator] <Boolean>]
 [[-passencoding] <Boolean>] [[-ipvendorid] <Boolean>] [[-ipattributetype] <Boolean>] [[-accounting] <Boolean>]
 [[-pwdvendorid] <Boolean>] [[-pwdattributetype] <Boolean>] [[-defaultauthenticationgroup] <Boolean>]
 [[-callingstationid] <Boolean>] [[-authservretry] <Boolean>] [[-authentication] <Boolean>]
 [[-tunnelendpointclientip] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for RADIUS action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetAuthenticationradiusaction -name <string>
```

An example how to unset authenticationradiusaction configuration Object(s).

## PARAMETERS

### -Name
Name for the RADIUS action. 
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.) pound (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after the RADIUS action is added.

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
Number of seconds the Citrix ADC waits for a response from the RADIUS server.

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
If enabled, the Citrix ADC IP address (NSIP) is sent to the RADIUS server as the Network Access Server IP (NASIP) address. 
The RADIUS protocol defines the meaning and use of the NASIP address. 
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
If configured, this string is sent to the RADIUS server as the Network Access Server ID (NASID).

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
RADIUS vendor ID attribute, used for RADIUS group extraction.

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
RADIUS attribute type, used for RADIUS group extraction.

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
RADIUS groups prefix string. 
This groups prefix precedes the group names within a RADIUS attribute for RADIUS group extraction.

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
RADIUS group separator string 
The group separator delimits group names within a RADIUS attribute for RADIUS group extraction.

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
Encoding type for passwords in RADIUS packets that the Citrix ADC sends to the RADIUS server. 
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
Vendor ID of the intranet IP attribute in the RADIUS response. 
NOTE: A value of 0 indicates that the attribute is not vendor encoded.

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
Remote IP address attribute type in a RADIUS response.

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
Whether the RADIUS server is currently accepting accounting messages. 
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
Vendor ID of the attribute, in the RADIUS response, used to extract the user password.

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
Vendor-specific password attribute type in a RADIUS response.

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
File Name : Invoke-ADCUnsetAuthenticationradiusaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationradiusaction
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

