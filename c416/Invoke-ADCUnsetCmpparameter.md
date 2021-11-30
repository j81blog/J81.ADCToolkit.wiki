# Invoke-ADCUnsetCmpparameter

## SYNOPSIS
Unset Compression configuration Object.

## SYNTAX

```
Invoke-ADCUnsetCmpparameter [[-policytype] <Boolean>] [[-cmplevel] <Boolean>] [[-quantumsize] <Boolean>]
 [[-servercmp] <Boolean>] [[-heurexpiry] <Boolean>] [[-heurexpirythres] <Boolean>]
 [[-heurexpiryhistwt] <Boolean>] [[-minressize] <Boolean>] [[-cmpbypasspct] <Boolean>] [[-cmponpush] <Boolean>]
 [[-addvaryheader] <Boolean>] [[-varyheadervalue] <Boolean>] [[-externalcache] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for CMP parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetCmpparameter
```

An example how to unset cmpparameter configuration Object(s).

## PARAMETERS

### -policytype
Type of the policy.
The only possible value is ADVANCED. 
Possible values = ADVANCED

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

### -cmplevel
Specify a compression level.
Available settings function as follows: 
* Optimal - Corresponds to a gzip GZIP level of 5-7. 
* Best speed - Corresponds to a gzip level of 1. 
* Best compression - Corresponds to a gzip level of 9. 
Possible values = optimal, bestspeed, bestcompression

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

### -quantumsize
Minimum quantum of data to be filled before compression begins.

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

### -servercmp
Allow the server to send compressed data to the Citrix ADC.
With the default setting, the Citrix ADC appliance handles all compression. 
Possible values = ON, OFF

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

### -heurexpiry
Heuristic basefile expiry. 
Possible values = ON, OFF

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

### -heurexpirythres
Threshold compression ratio for heuristic basefile expiry, multiplied by 100.
For example, to set the threshold ratio to 1.25, specify 125.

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

### -heurexpiryhistwt
For heuristic basefile expiry, weightage to be given to historical delta compression ratio, specified as percentage.
For example, to give 25% weightage to historical ratio (and therefore 75% weightage to the ratio for current delta compression transaction), specify 25.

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

### -minressize
Smallest response size, in bytes, to be compressed.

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

### -cmpbypasspct
Citrix ADC CPU threshold after which compression is not performed.
Range: 0 - 100.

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

### -cmponpush
Citrix ADC does not wait for the quantum to be filled before starting to compress data.
Upon receipt of a packet with a PUSH flag, the appliance immediately begins compression of the accumulated packets. 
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

### -addvaryheader
Control insertion of the Vary header in HTTP responses compressed by Citrix ADC.
Intermediate caches store different versions of the response for different values of the headers present in the Vary response header. 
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

### -varyheadervalue
The value of the HTTP Vary header for compressed responses.
If this argument is not specified, a default value of "Accept-Encoding" will be used.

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

### -externalcache
Enable insertion of Cache-Control: private response directive to indicate response message is intended for a single user and must not be cached by a shared or proxy cache. 
Possible values = YES, NO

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
File Name : Invoke-ADCUnsetCmpparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cmp/cmpparameter
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

