# Invoke-ADCUnsetSslservicegroup

## SYNOPSIS
Unset SSL configuration Object.

## SYNTAX

```
Invoke-ADCUnsetSslservicegroup [[-Servicegroupname] <String>] [[-sslprofile] <Boolean>]
 [[-sessreuse] <Boolean>] [[-sesstimeout] <Boolean>] [[-ssl3] <Boolean>] [[-tls1] <Boolean>]
 [[-tls11] <Boolean>] [[-tls12] <Boolean>] [[-tls13] <Boolean>] [[-snienable] <Boolean>]
 [[-ocspstapling] <Boolean>] [[-serverauth] <Boolean>] [[-commonname] <Boolean>] [[-sendclosenotify] <Boolean>]
 [[-strictsigdigestcheck] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for SSL service group resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetSslservicegroup -servicegroupname <string>
```

An example how to unset sslservicegroup configuration Object(s).

## PARAMETERS

### -Servicegroupname
Name of the SSL service group for which to set advanced configuration.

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

### -sslprofile
Name of the SSL profile that contains SSL settings for the Service Group.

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

### -sessreuse
State of session reuse.
Establishing the initial handshake requires CPU-intensive public key encryption operations.
With the ENABLED setting, session key exchange is avoided for session resumption requests received from the client. 
Possible values = ENABLED, DISABLED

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

### -sesstimeout
Time, in seconds, for which to keep the session active.
Any session resumption request received after the timeout period will require a fresh SSL handshake and establishment of a new SSL session.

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

### -ssl3
State of SSLv3 protocol support for the SSL service group. 
Note: On platforms with SSL acceleration chips, if the SSL chip does not support SSLv3, this parameter cannot be set to ENABLED. 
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

### -tls1
State of TLSv1.0 protocol support for the SSL service group. 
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

### -tls11
State of TLSv1.1 protocol support for the SSL service group. 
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

### -tls12
State of TLSv1.2 protocol support for the SSL service group. 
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

### -tls13
State of TLSv1.3 protocol support for the SSL service group. 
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

### -snienable
State of the Server Name Indication (SNI) feature on the service.
SNI helps to enable SSL encryption on multiple domains on a single virtual server or service if the domains are controlled by the same organization and share the same second-level domain name.
For example, *.sports.net can be used to secure domains such as login.sports.net and help.sports.net. 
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

### -ocspstapling
State of OCSP stapling support on the SSL virtual server.
Supported only if the protocol used is higher than SSLv3.
Possible values: 
ENABLED: The appliance sends a request to the OCSP responder to check the status of the server certificate and caches the response for the specified time.
If the response is valid at the time of SSL handshake with the client, the OCSP-based server certificate status is sent to the client during the handshake. 
DISABLED: The appliance does not check the status of the server certificate. 
Possible values = ENABLED, DISABLED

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

### -serverauth
State of server authentication support for the SSL service group. 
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

### -commonname
Name to be checked against the CommonName (CN) field in the server certificate bound to the SSL server.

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

### -sendclosenotify
Enable sending SSL Close-Notify at the end of a transaction. 
Possible values = YES, NO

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

### -strictsigdigestcheck
Parameter indicating to check whether peer's certificate is signed with one of signature-hash combination supported by Citrix ADC. 
Possible values = ENABLED, DISABLED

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
File Name : Invoke-ADCUnsetSslservicegroup
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslservicegroup
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

