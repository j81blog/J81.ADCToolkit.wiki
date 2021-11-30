# Invoke-ADCUnsetCacheparameter

## SYNOPSIS
Unset Integrated Caching configuration Object.

## SYNTAX

```
Invoke-ADCUnsetCacheparameter [[-memlimit] <Boolean>] [[-via] <Boolean>] [[-verifyusing] <Boolean>]
 [[-maxpostlen] <Boolean>] [[-prefetchmaxpending] <Boolean>] [[-enablebypass] <Boolean>]
 [[-undefaction] <Boolean>] [[-enablehaobjpersist] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for cache parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetCacheparameter
```

An example how to unset cacheparameter configuration Object(s).

## PARAMETERS

### -memlimit
Amount of memory available for storing the cache objects.
In practice, the amount of memory available for caching can be less than half the total memory of the Citrix ADC.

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

### -via
String to include in the Via header.
A Via header is inserted into all responses served from a content group if its Insert Via flag is set.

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

### -verifyusing
Criteria for deciding whether a cached object can be served for an incoming HTTP request.
Available settings function as follows: 
HOSTNAME - The URL, host name, and host port values in the incoming HTTP request header must match the cache policy.
The IP address and the TCP port of the destination host are not evaluated.
Do not use the HOSTNAME setting unless you are certain that no rogue client can access a rogue server through the cache. 
HOSTNAME_AND_IP - The URL, host name, host port in the incoming HTTP request header, and the IP address and TCP port of 
the destination server, must match the cache policy. 
DNS - The URL, host name and host port in the incoming HTTP request, and the TCP port must match the cache policy.
The host name is used for DNS lookup of the destination server's IP address, and is compared with the set of addresses returned by the DNS lookup. 
Possible values = HOSTNAME, HOSTNAME_AND_IP, DNS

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

### -maxpostlen
Maximum number of POST body bytes to consider when evaluating parameters for a content group for which you have configured hit parameters and invalidation parameters.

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

### -prefetchmaxpending
Maximum number of outstanding prefetches in the Integrated Cache.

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

### -enablebypass
Evaluate the request-time policies before attempting hit selection.
If set to NO, an incoming request for which a matching object is found in cache storage results in a response regardless of the policy configuration. 
If the request matches a policy with a NOCACHE action, the request bypasses all cache processing. 
This parameter does not affect processing of requests that match any invalidation policy. 
Possible values = YES, NO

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

### -undefaction
Action to take when a policy cannot be evaluated. 
Possible values = NOCACHE, RESET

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

### -enablehaobjpersist
The HA object persisting parameter.
When this value is set to YES, cache objects can be synced to Secondary in a HA deployment.
If set to NO, objects will never be synced to Secondary node. 
Possible values = YES, NO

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
File Name : Invoke-ADCUnsetCacheparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cache/cacheparameter
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

