# Invoke-ADCUpdateCmpparameter

## SYNOPSIS
Update Compression configuration Object.

## SYNTAX

```
Invoke-ADCUpdateCmpparameter [[-Cmplevel] <String>] [[-Quantumsize] <Double>] [[-Servercmp] <String>]
 [[-Heurexpiry] <String>] [[-Heurexpirythres] <Double>] [[-Heurexpiryhistwt] <Double>] [[-Minressize] <Double>]
 [[-Cmpbypasspct] <Double>] [[-Cmponpush] <String>] [[-Policytype] <String>] [[-Addvaryheader] <String>]
 [[-Varyheadervalue] <String>] [[-Externalcache] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for CMP parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateCmpparameter
```

An example how to update cmpparameter configuration Object(s).

## PARAMETERS

### -Cmplevel
Specify a compression level.
Available settings function as follows: 
* Optimal - Corresponds to a gzip GZIP level of 5-7. 
* Best speed - Corresponds to a gzip level of 1. 
* Best compression - Corresponds to a gzip level of 9. 
Possible values = optimal, bestspeed, bestcompression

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

### -Quantumsize
Minimum quantum of data to be filled before compression begins.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Servercmp
Allow the server to send compressed data to the Citrix ADC.
With the default setting, the Citrix ADC appliance handles all compression. 
Possible values = ON, OFF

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

### -Heurexpiry
Heuristic basefile expiry. 
Possible values = ON, OFF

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

### -Heurexpirythres
Threshold compression ratio for heuristic basefile expiry, multiplied by 100.
For example, to set the threshold ratio to 1.25, specify 125.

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

### -Heurexpiryhistwt
For heuristic basefile expiry, weightage to be given to historical delta compression ratio, specified as percentage.
For example, to give 25% weightage to historical ratio (and therefore 75% weightage to the ratio for current delta compression transaction), specify 25.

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

### -Minressize
Smallest response size, in bytes, to be compressed.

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

### -Cmpbypasspct
Citrix ADC CPU threshold after which compression is not performed.
Range: 0 - 100.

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

### -Cmponpush
Citrix ADC does not wait for the quantum to be filled before starting to compress data.
Upon receipt of a packet with a PUSH flag, the appliance immediately begins compression of the accumulated packets. 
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

### -Policytype
Type of the policy.
The only possible value is ADVANCED. 
Possible values = ADVANCED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Addvaryheader
Control insertion of the Vary header in HTTP responses compressed by Citrix ADC.
Intermediate caches store different versions of the response for different values of the headers present in the Vary response header. 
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

### -Varyheadervalue
The value of the HTTP Vary header for compressed responses.
If this argument is not specified, a default value of "Accept-Encoding" will be used.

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

### -Externalcache
Enable insertion of Cache-Control: private response directive to indicate response message is intended for a single user and must not be cached by a shared or proxy cache. 
Possible values = YES, NO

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
File Name : Invoke-ADCUpdateCmpparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cmp/cmpparameter/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

