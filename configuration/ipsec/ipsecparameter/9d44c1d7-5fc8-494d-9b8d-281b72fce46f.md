# Invoke-ADCUnsetIpsecparameter

## SYNOPSIS
Unset Ipsec configuration Object.

## SYNTAX

```
Invoke-ADCUnsetIpsecparameter [[-ikeversion] <Boolean>] [[-encalgo] <Boolean>] [[-hashalgo] <Boolean>]
 [[-lifetime] <Boolean>] [[-livenesscheckinterval] <Boolean>] [[-replaywindowsize] <Boolean>]
 [[-ikeretryinterval] <Boolean>] [[-perfectforwardsecrecy] <Boolean>] [[-retransmissiontime] <Boolean>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for IPSEC paramter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetIpsecparameter
```

An example how to unset ipsecparameter configuration Object(s).

## PARAMETERS

### -ikeversion
IKE Protocol Version. 
Possible values = V1, V2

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

### -encalgo
Type of encryption algorithm (Note: Selection of AES enables AES128). 
Possible values = AES, 3DES, AES192, AES256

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

### -hashalgo
Type of hashing algorithm. 
Possible values = HMAC_SHA1, HMAC_SHA256, HMAC_SHA384, HMAC_SHA512, HMAC_MD5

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

### -lifetime
Lifetime of IKE SA in seconds.
Lifetime of IPSec SA will be (lifetime of IKE SA/8).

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

### -livenesscheckinterval
Number of seconds after which a notify payload is sent to check the liveliness of the peer.
Additional retries are done as per retransmit interval setting.
Zero value disables liveliness checks.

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

### -replaywindowsize
IPSec Replay window size for the data traffic.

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

### -ikeretryinterval
IKE retry interval for bringing up the connection.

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

### -perfectforwardsecrecy
Enable/Disable PFS. 
Possible values = ENABLE, DISABLE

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

### -retransmissiontime
The interval in seconds to retry sending the IKE messages to peer, three consecutive attempts are done with doubled interval after every failure, 
increases for every retransmit till 6 retransmits.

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
File Name : Invoke-ADCUnsetIpsecparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ipsec/ipsecparameter
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

