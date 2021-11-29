# Invoke-ADCUnsetSslvserver

## SYNOPSIS
Unset SSL configuration Object.

## SYNTAX

```
Invoke-ADCUnsetSslvserver [[-Vservername] <String>] [[-cleartextport] <Boolean>] [[-dh] <Boolean>]
 [[-dhfile] <Boolean>] [[-dhcount] <Boolean>] [[-dhkeyexpsizelimit] <Boolean>] [[-ersa] <Boolean>]
 [[-ersacount] <Boolean>] [[-sessreuse] <Boolean>] [[-sesstimeout] <Boolean>] [[-cipherredirect] <Boolean>]
 [[-cipherurl] <Boolean>] [[-sslv2redirect] <Boolean>] [[-sslv2url] <Boolean>] [[-clientauth] <Boolean>]
 [[-clientcert] <Boolean>] [[-sslredirect] <Boolean>] [[-redirectportrewrite] <Boolean>] [[-ssl2] <Boolean>]
 [[-ssl3] <Boolean>] [[-tls1] <Boolean>] [[-tls11] <Boolean>] [[-tls12] <Boolean>] [[-tls13] <Boolean>]
 [[-dtls1] <Boolean>] [[-dtls12] <Boolean>] [[-snienable] <Boolean>] [[-ocspstapling] <Boolean>]
 [[-sendclosenotify] <Boolean>] [[-dtlsprofilename] <Boolean>] [[-sslprofile] <Boolean>] [[-hsts] <Boolean>]
 [[-maxage] <Boolean>] [[-includesubdomains] <Boolean>] [[-preload] <Boolean>]
 [[-strictsigdigestcheck] <Boolean>] [[-zerorttearlydata] <Boolean>]
 [[-tls13sessionticketsperauthcontext] <Boolean>] [[-dhekeyexchangewithpsk] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for SSL virtual server resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetSslvserver -vservername <string>
```

An example how to unset sslvserver configuration Object(s).

## PARAMETERS

### -Vservername
Name of the SSL virtual server for which to set advanced configuration.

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

### -cleartextport
Port on which clear-text data is sent by the appliance to the server.
Do not specify this parameter for SSL offloading with end-to-end encryption.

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

### -dh
State of Diffie-Hellman (DH) key exchange. 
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

### -dhfile
Name of and, optionally, path to the DH parameter file, in PEM format, to be installed.
/nsconfig/ssl/ is the default path.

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

### -dhcount
Number of interactions, between the client and the Citrix ADC, after which the DH private-public pair is regenerated.
A value of zero (0) specifies refresh every time.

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

### -dhkeyexpsizelimit
This option enables the use of NIST recommended (NIST Special Publication 800-56A) bit size for private-key size.
For example, for DH params of size 2048bit, the private-key size recommended is 224bits.
This is rounded-up to 256bits. 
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

### -ersa
State of Ephemeral RSA (eRSA) key exchange.
Ephemeral RSA allows clients that support only export ciphers to communicate with the secure server even if the server certificate does not support export clients.
The ephemeral RSA key is automatically generated when you bind an export cipher to an SSL or TCP-based SSL virtual server or service.
When you remove the export cipher, the eRSA key is not deleted.
It is reused at a later date when another export cipher is bound to an SSL or TCP-based SSL virtual server or service.
The eRSA key is deleted when the appliance restarts. 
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

### -ersacount
Refresh count for regeneration of the RSA public-key and private-key pair.
Zero (0) specifies infinite usage (no refresh).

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
Position: 10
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
Position: 11
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -cipherredirect
State of Cipher Redirect.
If cipher redirect is enabled, you can configure an SSL virtual server or service to display meaningful error messages if the SSL handshake fails because of a cipher mismatch between the virtual server or service and the client. 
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

### -cipherurl
The redirect URL to be used with the Cipher Redirect feature.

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

### -sslv2redirect
State of SSLv2 Redirect.
If SSLv2 redirect is enabled, you can configure an SSL virtual server or service to display meaningful error messages if the SSL handshake fails because of a protocol version mismatch between the virtual server or service and the client. 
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

### -sslv2url
URL of the page to which to redirect the client in case of a protocol version mismatch.
Typically, this page has a clear explanation of the error or an alternative location that the transaction can continue from.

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

### -clientauth
State of client authentication.
If client authentication is enabled, the virtual server terminates the SSL handshake if the SSL client does not provide a valid certificate. 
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

### -clientcert
Type of client authentication.
If this parameter is set to MANDATORY, the appliance terminates the SSL handshake if the SSL client does not provide a valid certificate.
With the OPTIONAL setting, the appliance requests a certificate from the SSL clients but proceeds with the SSL transaction even if the client presents an invalid certificate. 
Caution: Define proper access control policies before changing this setting to Optional. 
Possible values = Mandatory, Optional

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

### -sslredirect
State of HTTPS redirects for the SSL virtual server. 
For an SSL session, if the client browser receives a redirect message, the browser tries to connect to the new location.
However, the secure SSL session breaks if the object has moved from a secure site (https://) to an unsecure site (http://).
Typically, a warning message appears on the screen, prompting the user to continue or disconnect. 
If SSL Redirect is ENABLED, the redirect message is automatically converted from http:// to https:// and the SSL session does not break. 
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

### -redirectportrewrite
State of the port rewrite while performing HTTPS redirect.
If this parameter is ENABLED and the URL from the server does not contain the standard port, the port is rewritten to the standard. 
Possible values = ENABLED, DISABLED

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

### -ssl2
State of SSLv2 protocol support for the SSL Virtual Server. 
Possible values = ENABLED, DISABLED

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

### -ssl3
State of SSLv3 protocol support for the SSL Virtual Server. 
Note: On platforms with SSL acceleration chips, if the SSL chip does not support SSLv3, this parameter cannot be set to ENABLED. 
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

### -tls1
State of TLSv1.0 protocol support for the SSL Virtual Server. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tls11
State of TLSv1.1 protocol support for the SSL Virtual Server. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tls12
State of TLSv1.2 protocol support for the SSL Virtual Server. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tls13
State of TLSv1.3 protocol support for the SSL Virtual Server. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -dtls1
State of DTLSv1.0 protocol support for the SSL Virtual Server. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -dtls12
State of DTLSv1.2 protocol support for the SSL Virtual Server. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 27
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -snienable
State of the Server Name Indication (SNI) feature on the virtual server and service-based offload.
SNI helps to enable SSL encryption on multiple domains on a single virtual server or service if the domains are controlled by the same organization and share the same second-level domain name.
For example, *.sports.net can be used to secure domains such as login.sports.net and help.sports.net. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 28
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
. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 29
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
Position: 30
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -dtlsprofilename
Name of the DTLS profile whose settings are to be applied to the virtual server.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -sslprofile
Name of the SSL profile that contains SSL settings for the virtual server.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -hsts
State of HSTS protocol support for the SSL Virtual Server.
Using HSTS, a server can enforce the use of an HTTPS connection for all communication with a client. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 33
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -maxage
Set the maximum time, in seconds, in the strict transport security (STS) header during which the client must send only HTTPS requests to the server.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 34
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -includesubdomains
Enable HSTS for subdomains.
If set to Yes, a client must send only HTTPS requests for subdomains. 
Possible values = YES, NO

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 35
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -preload
Flag indicates the consent of the site owner to have their domain preloaded. 
Possible values = YES, NO

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 36
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -strictsigdigestcheck
Parameter indicating to check whether peer entity certificate during TLS1.2 handshake is signed with one of signature-hash combination supported by Citrix ADC. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 37
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -zerorttearlydata
State of TLS 1.3 0-RTT early data support for the SSL Virtual Server.
This setting only has an effect if resumption is enabled, as early data cannot be sent along with an initial handshake. 
Early application data has significantly different security properties - in particular there is no guarantee that the data cannot be replayed. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 38
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tls13sessionticketsperauthcontext
Number of tickets the SSL Virtual Server will issue anytime TLS 1.3 is negotiated, ticket-based resumption is enabled, and either (1) a handshake completes or (2) post-handhsake client auth completes. 
This value can be increased to enable clients to open multiple parallel connections using a fresh ticket for each connection. 
No tickets are sent if resumption is disabled.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 39
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -dhekeyexchangewithpsk
Whether or not the SSL Virtual Server will require a DHE key exchange to occur when a PSK is accepted during a TLS 1.3 resumption handshake. 
A DHE key exchange ensures forward secrecy even in the event that ticket keys are compromised, at the expense of an additional round trip and resources required to carry out the DHE key exchange. 
If disabled, a DHE key exchange will be performed when a PSK is accepted but only if requested by the client. 
If enabled, the server will require a DHE key exchange when a PSK is accepted regardless of whether the client supports combined PSK-DHE key exchange.
This setting only has an effect when resumption is enabled. 
Possible values = YES, NO

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 40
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
File Name : Invoke-ADCUnsetSslvserver
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslvserver
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

