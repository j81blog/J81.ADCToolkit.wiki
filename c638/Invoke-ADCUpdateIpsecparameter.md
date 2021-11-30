# Invoke-ADCUpdateIpsecparameter

## SYNOPSIS
Update Ipsec configuration Object.

## SYNTAX

```
Invoke-ADCUpdateIpsecparameter [[-Ikeversion] <String>] [[-Encalgo] <String[]>] [[-Hashalgo] <String[]>]
 [[-Lifetime] <Double>] [[-Livenesscheckinterval] <Double>] [[-Replaywindowsize] <Double>]
 [[-Ikeretryinterval] <Double>] [[-Perfectforwardsecrecy] <String>] [[-Retransmissiontime] <Double>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for IPSEC paramter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateIpsecparameter
```

An example how to update ipsecparameter configuration Object(s).

## PARAMETERS

### -Ikeversion
IKE Protocol Version. 
Possible values = V1, V2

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

### -Encalgo
Type of encryption algorithm (Note: Selection of AES enables AES128). 
Possible values = AES, 3DES, AES192, AES256

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Hashalgo
Type of hashing algorithm. 
Possible values = HMAC_SHA1, HMAC_SHA256, HMAC_SHA384, HMAC_SHA512, HMAC_MD5

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Lifetime
Lifetime of IKE SA in seconds.
Lifetime of IPSec SA will be (lifetime of IKE SA/8).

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

### -Livenesscheckinterval
Number of seconds after which a notify payload is sent to check the liveliness of the peer.
Additional retries are done as per retransmit interval setting.
Zero value disables liveliness checks.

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

### -Replaywindowsize
IPSec Replay window size for the data traffic.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ikeretryinterval
IKE retry interval for bringing up the connection.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Perfectforwardsecrecy
Enable/Disable PFS. 
Possible values = ENABLE, DISABLE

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

### -Retransmissiontime
The interval in seconds to retry sending the IKE messages to peer, three consecutive attempts are done with doubled interval after every failure, 
increases for every retransmit till 6 retransmits.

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
File Name : Invoke-ADCUpdateIpsecparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ipsec/ipsecparameter/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

