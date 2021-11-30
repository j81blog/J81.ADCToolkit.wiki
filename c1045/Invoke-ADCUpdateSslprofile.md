# Invoke-ADCUpdateSslprofile

## SYNOPSIS
Update SSL configuration Object.

## SYNTAX

```
Invoke-ADCUpdateSslprofile [-Name] <String> [[-Ssllogprofile] <String>] [[-Dh] <String>] [[-Dhfile] <String>]
 [[-Dhcount] <Double>] [[-Dhkeyexpsizelimit] <String>] [[-Ersa] <String>] [[-Ersacount] <Double>]
 [[-Sessreuse] <String>] [[-Sesstimeout] <Double>] [[-Cipherredirect] <String>] [[-Cipherurl] <String>]
 [[-Clientauth] <String>] [[-Clientcert] <String>] [[-Sslredirect] <String>] [[-Redirectportrewrite] <String>]
 [[-Ssl3] <String>] [[-Tls1] <String>] [[-Tls11] <String>] [[-Tls12] <String>] [[-Tls13] <String>]
 [[-Snienable] <String>] [[-Ocspstapling] <String>] [[-Serverauth] <String>] [[-Commonname] <String>]
 [[-Pushenctrigger] <String>] [[-Sendclosenotify] <String>] [[-Cleartextport] <Int32>]
 [[-Insertionencoding] <String>] [[-Denysslreneg] <String>] [[-Quantumsize] <String>]
 [[-Strictcachecks] <String>] [[-Encrypttriggerpktcount] <Double>] [[-Pushflag] <Double>]
 [[-Dropreqwithnohostheader] <String>] [[-Snihttphostmatch] <String>] [[-Pushenctriggertimeout] <Double>]
 [[-Ssltriggertimeout] <Double>] [[-Clientauthuseboundcachain] <String>] [[-Sslinterception] <String>]
 [[-Sslireneg] <String>] [[-Ssliocspcheck] <String>] [[-Sslimaxsessperserver] <Double>] [[-Hsts] <String>]
 [[-Maxage] <Double>] [[-Includesubdomains] <String>] [[-Preload] <String>] [[-Sessionticket] <String>]
 [[-Sessionticketlifetime] <Double>] [[-Sessionticketkeyrefresh] <String>] [[-Sessionticketkeydata] <String>]
 [[-Sessionkeylifetime] <Double>] [[-Prevsessionkeylifetime] <Double>] [[-Ciphername] <String>]
 [[-Cipherpriority] <Double>] [[-Strictsigdigestcheck] <String>] [[-Skipclientcertpolicycheck] <String>]
 [[-Zerorttearlydata] <String>] [[-Tls13sessionticketsperauthcontext] <Double>]
 [[-Dhekeyexchangewithpsk] <String>] [[-Allowextendedmastersecret] <String>] [[-Alpnprotocol] <String>]
 [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for SSL profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateSslprofile -name <string>
```

An example how to update sslprofile configuration Object(s).

## PARAMETERS

### -Name
Name for the SSL profile.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the profile is created.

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

### -Ssllogprofile
The name of the ssllogprofile.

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

### -Dh
State of Diffie-Hellman (DH) key exchange. 
This parameter is not applicable when configuring a backend profile. 
Possible values = ENABLED, DISABLED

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

### -Dhfile
The file name and path for the DH parameter.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dhcount
Number of interactions, between the client and the Citrix ADC, after which the DH private-public pair is regenerated.
A value of zero (0) specifies refresh every time. 
This parameter is not applicable when configuring a backend profile.
Allowed DH count values are 0 and \>= 500.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dhkeyexpsizelimit
This option enables the use of NIST recommended (NIST Special Publication 800-56A) bit size for private-key size.
For example, for DH params of size 2048bit, the private-key size recommended is 224bits.
This is rounded-up to 256bits. 
Possible values = ENABLED, DISABLED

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

### -Ersa
State of Ephemeral RSA (eRSA) key exchange.
Ephemeral RSA allows clients that support only export ciphers to communicate with the secure server even if the server certificate does not support export clients.
The ephemeral RSA key is automatically generated when you bind an export cipher to an SSL or TCP-based SSL virtual server or service.
When you remove the export cipher, the eRSA key is not deleted.
It is reused at a later date when another export cipher is bound to an SSL or TCP-based SSL virtual server or service.
The eRSA key is deleted when the appliance restarts. 
This parameter is not applicable when configuring a backend profile. 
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

### -Ersacount
The refresh count for the re-generation of RSA public-key and private-key pair.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sessreuse
State of session reuse.
Establishing the initial handshake requires CPU-intensive public key encryption operations.
With the ENABLED setting, session key exchange is avoided for session resumption requests received from the client. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sesstimeout
The Session timeout value in seconds.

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

### -Cipherredirect
State of Cipher Redirect.
If this parameter is set to ENABLED, you can configure an SSL virtual server or service to display meaningful error messages if the SSL handshake fails because of a cipher mismatch between the virtual server or service and the client. 
This parameter is not applicable when configuring a backend profile. 
Possible values = ENABLED, DISABLED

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

### -Cipherurl
The redirect URL to be used with the Cipher Redirect feature.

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

### -Clientauth
State of client authentication.
In service-based SSL offload, the service terminates the SSL handshake if the SSL client does not provide a valid certificate. 
This parameter is not applicable when configuring a backend profile. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clientcert
The rule for client certificate requirement in client authentication. 
Possible values = Mandatory, Optional

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sslredirect
State of HTTPS redirects for the SSL service. 
For an SSL session, if the client browser receives a redirect message, the browser tries to connect to the new location.
However, the secure SSL session breaks if the object has moved from a secure site (https://) to an unsecure site (http://).
Typically, a warning message appears on the screen, prompting the user to continue or disconnect. 
If SSL Redirect is ENABLED, the redirect message is automatically converted from http:// to https:// and the SSL session does not break. 
This parameter is not applicable when configuring a backend profile. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Redirectportrewrite
State of the port rewrite while performing HTTPS redirect.
If this parameter is set to ENABLED, and the URL from the server does not contain the standard port, the port is rewritten to the standard. 
Possible values = ENABLED, DISABLED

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

### -Ssl3
State of SSLv3 protocol support for the SSL profile. 
Note: On platforms with SSL acceleration chips, if the SSL chip does not support SSLv3, this parameter cannot be set to ENABLED. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tls1
State of TLSv1.0 protocol support for the SSL profile. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tls11
State of TLSv1.1 protocol support for the SSL profile. 
Possible values = ENABLED, DISABLED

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

### -Tls12
State of TLSv1.2 protocol support for the SSL profile. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tls13
State of TLSv1.3 protocol support for the SSL profile. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Snienable
State of the Server Name Indication (SNI) feature on the virtual server and service-based offload.
SNI helps to enable SSL encryption on multiple domains on a single virtual server or service if the domains are controlled by the same organization and share the same second-level domain name.
For example, *.sports.net can be used to secure domains such as login.sports.net and help.sports.net. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ocspstapling
State of OCSP stapling support on the SSL virtual server.
Supported only if the protocol used is higher than SSLv3.
Possible values: 
ENABLED: The appliance sends a request to the OCSP responder to check the status of the server certificate and caches the response for the specified time.
If the response is valid at the time of SSL handshake with the client, the OCSP-based server certificate status is sent to the client during the handshake. 
DISABLED: The appliance does not check the status of the server certificate.
. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Serverauth
State of server authentication support for the SSL Backend profile. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Commonname
Name to be checked against the CommonName (CN) field in the server certificate bound to the SSL server.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Pushenctrigger
Trigger encryption on the basis of the PUSH flag value.
Available settings function as follows: 
* ALWAYS - Any PUSH packet triggers encryption. 
* IGNORE - Ignore PUSH packet for triggering encryption. 
* MERGE - For a consecutive sequence of PUSH packets, the last PUSH packet triggers encryption. 
* TIMER - PUSH packet triggering encryption is delayed by the time defined in the set ssl parameter command or in the Change Advanced SSL Settings dialog box. 
Possible values = Always, Merge, Ignore, Timer

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 27
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sendclosenotify
Enable sending SSL Close-Notify at the end of a transaction. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 28
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cleartextport
Port on which clear-text data is sent by the appliance to the server.
Do not specify this parameter for SSL offloading with end-to-end encryption. 
* in CLI is represented as 65535 in NITRO API

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 29
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Insertionencoding
Encoding method used to insert the subject or issuer's name in HTTP requests to servers. 
Possible values = Unicode, UTF-8

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 30
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Denysslreneg
Deny renegotiation in specified circumstances.
Available settings function as follows: 
* NO - Allow SSL renegotiation. 
* FRONTEND_CLIENT - Deny secure and nonsecure SSL renegotiation initiated by the client. 
* FRONTEND_CLIENTSERVER - Deny secure and nonsecure SSL renegotiation initiated by the client or the Citrix ADC during policy-based client authentication. 
* ALL - Deny all secure and nonsecure SSL renegotiation. 
* NONSECURE - Deny nonsecure SSL renegotiation.
Allows only clients that support RFC 5746. 
Possible values = NO, FRONTEND_CLIENT, FRONTEND_CLIENTSERVER, ALL, NONSECURE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Quantumsize
Amount of data to collect before the data is pushed to the crypto hardware for encryption.
For large downloads, a larger quantum size better utilizes the crypto resources. 
Possible values = 4096, 8192, 16384

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Strictcachecks
Enable strict CA certificate checks on the appliance. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 33
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Encrypttriggerpktcount
Maximum number of queued packets after which encryption is triggered.
Use this setting for SSL transactions that send small packets from server to Citrix ADC.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 34
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Pushflag
Insert PUSH flag into decrypted, encrypted, or all records.
If the PUSH flag is set to a value other than 0, the buffered records are forwarded on the basis of the value of the PUSH flag.
Available settings function as follows: 
0 - Auto (PUSH flag is not set.) 
1 - Insert PUSH flag into every decrypted record. 
2 -Insert PUSH flag into every encrypted record. 
3 - Insert PUSH flag into every decrypted and encrypted record.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 35
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dropreqwithnohostheader
Host header check for SNI enabled sessions.
If this check is enabled and the HTTP request does not contain the host header for SNI enabled sessions(i.e vserver or profile bound to vserver has SNI enabled and 'Client Hello' arrived with SNI extension), the request is dropped. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 36
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Snihttphostmatch
Controls how the HTTP 'Host' header value is validated.
These checks are performed only if the session is SNI enabled (i.e when vserver or profile bound to vserver has SNI enabled and 'Client Hello' arrived with SNI extension) and HTTP request contains 'Host' header. 
Available settings function as follows: 
CERT - Request is forwarded if the 'Host' value is covered 
by the certificate used to establish this SSL session. 
Note: 'CERT' matching mode cannot be applied in 
TLS 1.3 connections established by resuming from a 
previous TLS 1.3 session.
On these connections, 'STRICT' 
matching mode will be used instead. 
STRICT - Request is forwarded only if value of 'Host' header 
in HTTP is identical to the 'Server name' value passed 
in 'Client Hello' of the SSL connection. 
NO - No validation is performed on the HTTP 'Host' 
header value. 
Possible values = NO, CERT, STRICT

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 37
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Pushenctriggertimeout
PUSH encryption trigger timeout value.
The timeout value is applied only if you set the Push Encryption Trigger parameter to Timer in the SSL virtual server settings.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 38
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ssltriggertimeout
Time, in milliseconds, after which encryption is triggered for transactions that are not tracked on the Citrix ADC because their length is not known.
There can be a delay of up to 10ms from the specified timeout value before the packet is pushed into the queue.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 39
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clientauthuseboundcachain
Certficates bound on the VIP are used for validating the client cert.
Certficates came along with client cert are not used for validating the client cert. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 40
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sslinterception
Enable or disable transparent interception of SSL sessions. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 41
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sslireneg
Enable or disable triggering the client renegotiation when renegotiation request is received from the origin server. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 42
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ssliocspcheck
Enable or disable OCSP check for origin server certificate. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 43
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sslimaxsessperserver
Maximum ssl session to be cached per dynamic origin server.
A unique ssl session is created for each SNI received from the client on ClientHello and the matching session is used for server session reuse.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 44
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Hsts
State of HSTS protocol support for the SSL profile.
Using HSTS, a server can enforce the use of an HTTPS connection for all communication with a client. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 45
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Maxage
Set the maximum time, in seconds, in the strict transport security (STS) header during which the client must send only HTTPS requests to the server.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 46
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Includesubdomains
Enable HSTS for subdomains.
If set to Yes, a client must send only HTTPS requests for subdomains. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 47
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Preload
Flag indicates the consent of the site owner to have their domain preloaded. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 48
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sessionticket
This option enables the use of session tickets, as per the RFC 5077. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 49
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sessionticketlifetime
This option sets the life time of session tickets issued by NS in secs.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 50
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sessionticketkeyrefresh
This option enables the use of session tickets, as per the RFC 5077. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 51
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sessionticketkeydata
Session ticket enc/dec key, admin can set it.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 52
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sessionkeylifetime
This option sets the life time of symm key used to generate session tickets issued by NS in secs.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 53
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Prevsessionkeylifetime
This option sets the life time of symm key used to generate session tickets issued by NS in secs.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 54
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ciphername
The cipher group/alias/individual cipher configuration.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 55
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cipherpriority
cipher priority.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 56
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Strictsigdigestcheck
Parameter indicating to check whether peer entity certificate during TLS1.2 handshake is signed with one of signature-hash combination supported by Citrix ADC. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 57
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Skipclientcertpolicycheck
This flag controls the processing of X509 certificate policies.
If this option is Enabled, then the policy check in Client authentication will be skipped.
This option can be used only when Client Authentication is Enabled and ClientCert is set to Mandatory. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 58
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Zerorttearlydata
State of TLS 1.3 0-RTT early data support for the SSL Virtual Server.
This setting only has an effect if resumption is enabled, as early data cannot be sent along with an initial handshake. 
Early application data has significantly different security properties - in particular there is no guarantee that the data cannot be replayed. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 59
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tls13sessionticketsperauthcontext
Number of tickets the SSL Virtual Server will issue anytime TLS 1.3 is negotiated, ticket-based resumption is enabled, and either (1) a handshake completes or (2) post-handhsake client auth completes. 
This value can be increased to enable clients to open multiple parallel connections using a fresh ticket for each connection. 
No tickets are sent if resumption is disabled.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 60
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dhekeyexchangewithpsk
Whether or not the SSL Virtual Server will require a DHE key exchange to occur when a PSK is accepted during a TLS 1.3 resumption handshake. 
A DHE key exchange ensures forward secrecy even in the event that ticket keys are compromised, at the expense of an additional round trip and resources required to carry out the DHE key exchange. 
If disabled, a DHE key exchange will be performed when a PSK is accepted but only if requested by the client. 
If enabled, the server will require a DHE key exchange when a PSK is accepted regardless of whether the client supports combined PSK-DHE key exchange.
This setting only has an effect when resumption is enabled. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 61
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Allowextendedmastersecret
When set to YES, attempt to use the TLS Extended Master Secret (EMS, as 
described in RFC 7627) when negotiating TLS 1.0, TLS 1.1 and TLS 1.2 
connection parameters.
EMS must be supported by both the TLS client and server 
in order to be enabled during a handshake.
This setting applies to both 
frontend and backend SSL profiles. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 62
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Alpnprotocol
Application protocol supported by the server and used in negotiation of the protocol with the client.
Possible values are HTTP1.1, HTTP2 and NONE.
Default value is NONE which implies application protocol is not enabled hence remain unknown to the TLS layer.
This parameter is relevant only if SSL connection is handled by the virtual server of the type SSL_TCP. 
Possible values = NONE, HTTP1.1, HTTP2

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 63
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created sslprofile item.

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
File Name : Invoke-ADCUpdateSslprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

