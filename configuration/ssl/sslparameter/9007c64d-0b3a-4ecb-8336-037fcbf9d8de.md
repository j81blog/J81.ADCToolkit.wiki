# Invoke-ADCUnsetSslparameter

## SYNOPSIS
Unset SSL configuration Object.

## SYNTAX

```
Invoke-ADCUnsetSslparameter [[-quantumsize] <Boolean>] [[-crlmemorysizemb] <Boolean>]
 [[-strictcachecks] <Boolean>] [[-ssltriggertimeout] <Boolean>] [[-sendclosenotify] <Boolean>]
 [[-encrypttriggerpktcount] <Boolean>] [[-denysslreneg] <Boolean>] [[-insertionencoding] <Boolean>]
 [[-ocspcachesize] <Boolean>] [[-pushflag] <Boolean>] [[-dropreqwithnohostheader] <Boolean>]
 [[-snihttphostmatch] <Boolean>] [[-pushenctriggertimeout] <Boolean>] [[-cryptodevdisablelimit] <Boolean>]
 [[-undefactioncontrol] <Boolean>] [[-undefactiondata] <Boolean>] [[-defaultprofile] <Boolean>]
 [[-softwarecryptothreshold] <Boolean>] [[-hybridfipsmode] <Boolean>] [[-sigdigesttype] <Boolean>]
 [[-sslierrorcache] <Boolean>] [[-sslimaxerrorcachemem] <Boolean>] [[-insertcertspace] <Boolean>]
 [[-ndcppcompliancecertcheck] <Boolean>] [[-heterogeneoussslhw] <Boolean>] [[-operationqueuelimit] <Boolean>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for SSL parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetSslparameter
```

An example how to unset sslparameter configuration Object(s).

## PARAMETERS

### -quantumsize
Amount of data to collect before the data is pushed to the crypto hardware for encryption.
For large downloads, a larger quantum size better utilizes the crypto resources. 
Possible values = 4096, 8192, 16384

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

### -crlmemorysizemb
Maximum memory size to use for certificate revocation lists (CRLs).
This parameter reserves memory for a CRL but sets a limit to the maximum memory that the CRLs loaded on the appliance can consume.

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

### -strictcachecks
Enable strict CA certificate checks on the appliance. 
Possible values = YES, NO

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

### -ssltriggertimeout
Time, in milliseconds, after which encryption is triggered for transactions that are not tracked on the Citrix ADC because their length is not known.
There can be a delay of up to 10ms from the specified timeout value before the packet is pushed into the queue.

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

### -sendclosenotify
Send an SSL Close-Notify message to the client at the end of a transaction. 
Possible values = YES, NO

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

### -encrypttriggerpktcount
Maximum number of queued packets after which encryption is triggered.
Use this setting for SSL transactions that send small packets from server to Citrix ADC.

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

### -denysslreneg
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
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -insertionencoding
Encoding method used to insert the subject or issuer's name in HTTP requests to servers. 
Possible values = Unicode, UTF-8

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

### -ocspcachesize
Size, per packet engine, in megabytes, of the OCSP cache.
A maximum of 10% of the packet engine memory can be assigned.
Because the maximum allowed packet engine memory is 4GB, the maximum value that can be assigned to the OCSP cache is approximately 410 MB.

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

### -pushflag
Insert PUSH flag into decrypted, encrypted, or all records.
If the PUSH flag is set to a value other than 0, the buffered records are forwarded on the basis of the value of the PUSH flag.
Available settings function as follows: 
0 - Auto (PUSH flag is not set.) 
1 - Insert PUSH flag into every decrypted record. 
2 -Insert PUSH flag into every encrypted record. 
3 - Insert PUSH flag into every decrypted and encrypted record.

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

### -dropreqwithnohostheader
Host header check for SNI enabled sessions.
If this check is enabled and the HTTP request does not contain the host header for SNI enabled sessions(i.e vserver or profile bound to vserver has SNI enabled and 'Client Hello' arrived with SNI extension), the request is dropped. 
Possible values = YES, NO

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

### -snihttphostmatch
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
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -pushenctriggertimeout
PUSH encryption trigger timeout value.
The timeout value is applied only if you set the Push Encryption Trigger parameter to Timer in the SSL virtual server settings.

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

### -cryptodevdisablelimit
Limit to the number of disabled SSL chips after which the ADC restarts.
A value of zero implies that the ADC does not automatically restart.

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

### -undefactioncontrol
Name of the undefined built-in control action: CLIENTAUTH, NOCLIENTAUTH, NOOP, RESET, or DROP.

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

### -undefactiondata
Name of the undefined built-in data action: NOOP, RESET or DROP.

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

### -defaultprofile
Global parameter used to enable default profile feature. 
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

### -softwarecryptothreshold
Citrix ADC CPU utilization threshold (in percentage) beyond which crypto operations are not done in software. 
A value of zero implies that CPU is not utilized for doing crypto in software.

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

### -hybridfipsmode
When this mode is enabled, system will use additional crypto hardware to accelerate symmetric crypto operations. 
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

### -sigdigesttype
Signature Digest Algorithms that are supported by appliance.
Default value is "ALL" and it will enable the following algorithms depending on the platform. 
On VPX: ECDSA-SHA1 ECDSA-SHA224 ECDSA-SHA256 ECDSA-SHA384 ECDSA-SHA512 RSA-SHA1 RSA-SHA224 RSA-SHA256 RSA-SHA384 RSA-SHA512 DSA-SHA1 DSA-SHA224 DSA-SHA256 DSA-SHA384 DSA-SHA512 
On MPX with Nitrox-III and coleto cards: RSA-SHA1 RSA-SHA224 RSA-SHA256 RSA-SHA384 RSA-SHA512 ECDSA-SHA1 ECDSA-SHA224 ECDSA-SHA256 ECDSA-SHA384 ECDSA-SHA512 
Others: RSA-SHA1 RSA-SHA224 RSA-SHA256 RSA-SHA384 RSA-SHA512. 
Note:ALL doesnot include RSA-MD5 for any platform. 
Possible values = ALL, RSA-MD5, RSA-SHA1, RSA-SHA224, RSA-SHA256, RSA-SHA384, RSA-SHA512, DSA-SHA1, DSA-SHA224, DSA-SHA256, DSA-SHA384, DSA-SHA512, ECDSA-SHA1, ECDSA-SHA224, ECDSA-SHA256, ECDSA-SHA384, ECDSA-SHA512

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

### -sslierrorcache
Enable or disable dynamically learning and caching the learned information to make the subsequent interception or bypass decision.
When enabled, NS does the lookup of this cached data to do early bypass. 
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

### -sslimaxerrorcachemem
Specify the maximum memory that can be used for caching the learned data.
This memory is used as a LRU cache so that the old entries gets replaced with new entry once the set memory limit is fully utilised.
A value of 0 decides the limit automatically.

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

### -insertcertspace
To insert space between lines in the certificate header of request. 
Possible values = YES, NO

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

### -ndcppcompliancecertcheck
Applies when the Citrix ADC appliance acts as a client (back-end connection). 
Settings apply as follows: 
YES - During certificate verification, ignore the common name if SAN is present in the certificate. 
NO - Do not ignore common name. 
Possible values = YES, NO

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

### -heterogeneoussslhw
To support both cavium and coleto based platforms in cluster environment, this mode has to be enabled. 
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

### -operationqueuelimit
Limit in percentage of capacity of the crypto operations queue beyond which new SSL connections are not accepted until the queue is reduced.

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
File Name : Invoke-ADCUnsetSslparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslparameter
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

