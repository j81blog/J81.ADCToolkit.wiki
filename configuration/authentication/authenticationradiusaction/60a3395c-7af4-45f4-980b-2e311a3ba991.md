# Invoke-ADCAddAuthenticationradiusaction

## SYNOPSIS
Add Authentication configuration Object.

## SYNTAX

```
Invoke-ADCAddAuthenticationradiusaction [-Name] <String> [[-Serverip] <String>] [[-Servername] <String>]
 [[-Serverport] <Int32>] [[-Authtimeout] <Double>] [-Radkey] <String> [[-Radnasip] <String>]
 [[-Radnasid] <String>] [[-Radvendorid] <Double>] [[-Radattributetype] <Double>] [[-Radgroupsprefix] <String>]
 [[-Radgroupseparator] <String>] [[-Passencoding] <String>] [[-Ipvendorid] <Double>]
 [[-Ipattributetype] <Double>] [[-Accounting] <String>] [[-Pwdvendorid] <Double>]
 [[-Pwdattributetype] <Double>] [[-Defaultauthenticationgroup] <String>] [[-Callingstationid] <String>]
 [[-Authservretry] <Double>] [[-Authentication] <String>] [[-Tunnelendpointclientip] <String>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for RADIUS action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddAuthenticationradiusaction -name <string> -radkey <string>
```

An example how to add authenticationradiusaction configuration Object(s).

## PARAMETERS

### -Name
Name for the RADIUS action. 
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.) pound (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after the RADIUS action is added.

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

### -Serverip
IP address assigned to the RADIUS server.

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

### -Servername
RADIUS server name as a FQDN.
Mutually exclusive with RADIUS IP address.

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

### -Serverport
Port number on which the RADIUS server listens for connections.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Authtimeout
Number of seconds the Citrix ADC waits for a response from the RADIUS server.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 3
Accept pipeline input: False
Accept wildcard characters: False
```

### -Radkey
Key shared between the RADIUS server and the Citrix ADC. 
Required to allow the Citrix ADC to communicate with the RADIUS server.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Radnasip
If enabled, the Citrix ADC IP address (NSIP) is sent to the RADIUS server as the Network Access Server IP (NASIP) address. 
The RADIUS protocol defines the meaning and use of the NASIP address. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Radnasid
If configured, this string is sent to the RADIUS server as the Network Access Server ID (NASID).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Radvendorid
RADIUS vendor ID attribute, used for RADIUS group extraction.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Radattributetype
RADIUS attribute type, used for RADIUS group extraction.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Radgroupsprefix
RADIUS groups prefix string. 
This groups prefix precedes the group names within a RADIUS attribute for RADIUS group extraction.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Radgroupseparator
RADIUS group separator string 
The group separator delimits group names within a RADIUS attribute for RADIUS group extraction.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Passencoding
Encoding type for passwords in RADIUS packets that the Citrix ADC sends to the RADIUS server. 
Possible values = pap, chap, mschapv1, mschapv2

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: Pap
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ipvendorid
Vendor ID of the intranet IP attribute in the RADIUS response. 
NOTE: A value of 0 indicates that the attribute is not vendor encoded.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ipattributetype
Remote IP address attribute type in a RADIUS response.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Accounting
Whether the RADIUS server is currently accepting accounting messages. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Pwdvendorid
Vendor ID of the attribute, in the RADIUS response, used to extract the user password.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Pwdattributetype
Vendor-specific password attribute type in a RADIUS response.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Defaultauthenticationgroup
This is the default group that is chosen when the authentication succeeds in addition to extracted groups.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Callingstationid
Send Calling-Station-ID of the client to the RADIUS server.
IP Address of the client is sent as its Calling-Station-ID. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Authservretry
Number of retry by the Citrix ADC before getting response from the RADIUS server.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: 3
Accept pipeline input: False
Accept wildcard characters: False
```

### -Authentication
Configure the RADIUS server state to accept or refuse authentication messages. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: ON
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tunnelendpointclientip
Send Tunnel Endpoint Client IP address to the RADIUS server. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created authenticationradiusaction item.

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
File Name : Invoke-ADCAddAuthenticationradiusaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationradiusaction/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

