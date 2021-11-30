# Invoke-ADCAddCachecontentgroup

## SYNOPSIS
Add Integrated Caching configuration Object.

## SYNTAX

```
Invoke-ADCAddCachecontentgroup [-Name] <String> [[-Weakposrelexpiry] <Double>] [[-Heurexpiryparam] <Double>]
 [[-Relexpiry] <Double>] [[-Relexpirymillisec] <Double>] [[-Absexpiry] <String[]>] [[-Absexpirygmt] <String[]>]
 [[-Weaknegrelexpiry] <Double>] [[-Hitparams] <String[]>] [[-Invalparams] <String[]>]
 [[-Ignoreparamvaluecase] <String>] [[-Matchcookies] <String>] [[-Invalrestrictedtohost] <String>]
 [[-Polleverytime] <String>] [[-Ignorereloadreq] <String>] [[-Removecookies] <String>] [[-Prefetch] <String>]
 [[-Prefetchperiod] <Double>] [[-Prefetchperiodmillisec] <Double>] [[-Prefetchmaxpending] <Double>]
 [[-Flashcache] <String>] [[-Expireatlastbyte] <String>] [[-Insertvia] <String>] [[-Insertage] <String>]
 [[-Insertetag] <String>] [[-Cachecontrol] <String>] [[-Quickabortsize] <Double>] [[-Minressize] <Double>]
 [[-Maxressize] <Double>] [[-Memlimit] <Double>] [[-Ignorereqcachinghdrs] <String>] [[-Minhits] <Int32>]
 [[-Alwaysevalpolicies] <String>] [[-Persistha] <String>] [[-Pinned] <String>] [[-Lazydnsresolve] <String>]
 [[-Hitselector] <String>] [[-Invalselector] <String>] [[-Type] <String>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for Integrated Cache content group resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddCachecontentgroup -name <string>
```

An example how to add cachecontentgroup configuration Object(s).

## PARAMETERS

### -Name
Name for the content group.
Must begin with an ASCII alphabetic or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the content group is created.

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

### -Weakposrelexpiry
Relative expiry time, in seconds, for expiring positive responses with response codes between 200 and 399.
Cannot be used in combination with other Expiry attributes.
Similar to -relExpiry but has lower precedence.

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

### -Heurexpiryparam
Heuristic expiry time, in percent of the duration, since the object was last modified.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Relexpiry
Relative expiry time, in seconds, after which to expire an object cached in this content group.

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

### -Relexpirymillisec
Relative expiry time, in milliseconds, after which to expire an object cached in this content group.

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

### -Absexpiry
Local time, up to 4 times a day, at which all objects in the content group must expire. 
CLI Users: 
For example, to specify that the objects in the content group should expire by 11:00 PM, type the following command: add cache contentgroup \<contentgroup name\> -absexpiry 23:00 
To specify that the objects in the content group should expire at 10:00 AM, 3 PM, 6 PM, and 11:00 PM, type: add cache contentgroup \<contentgroup name\> -absexpiry 10:00 15:00 18:00 23:00.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Absexpirygmt
Coordinated Universal Time (GMT), up to 4 times a day, when all objects in the content group must expire.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Weaknegrelexpiry
Relative expiry time, in seconds, for expiring negative responses.
This value is used only if the expiry time cannot be determined from any other source.
It is applicable only to the following status codes: 307, 403, 404, and 410.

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

### -Hitparams
Parameters to use for parameterized hit evaluation of an object.
Up to 128 parameters can be specified.
Mutually exclusive with the Hit Selector parameter.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Invalparams
Parameters for parameterized invalidation of an object.
You can specify up to 8 parameters.
Mutually exclusive with invalSelector.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ignoreparamvaluecase
Ignore case when comparing parameter values during parameterized hit evaluation.
(Parameter value case is ignored by default during parameterized invalidation.). 
Possible values = YES, NO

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

### -Matchcookies
Evaluate for parameters in the cookie header also. 
Possible values = YES, NO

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

### -Invalrestrictedtohost
Take the host header into account during parameterized invalidation. 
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

### -Polleverytime
Always poll for the objects in this content group.
That is, retrieve the objects from the origin server whenever they are requested. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ignorereloadreq
Ignore any request to reload a cached object from the origin server. 
To guard against Denial of Service attacks, set this parameter to YES.
For RFC-compliant behavior, set it to NO. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: YES
Accept pipeline input: False
Accept wildcard characters: False
```

### -Removecookies
Remove cookies from responses. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: YES
Accept pipeline input: False
Accept wildcard characters: False
```

### -Prefetch
Attempt to refresh objects that are about to go stale. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: YES
Accept pipeline input: False
Accept wildcard characters: False
```

### -Prefetchperiod
Time period, in seconds before an object's calculated expiry time, during which to attempt prefetch.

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

### -Prefetchperiodmillisec
Time period, in milliseconds before an object's calculated expiry time, during which to attempt prefetch.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Prefetchmaxpending
Maximum number of outstanding prefetches that can be queued for the content group.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Flashcache
Perform flash cache.
Mutually exclusive with Poll Every Time (PET) on the same content group. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Expireatlastbyte
Force expiration of the content immediately after the response is downloaded (upon receipt of the last byte of the response body).
Applicable only to positive responses. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Insertvia
Insert a Via header into the response. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: YES
Accept pipeline input: False
Accept wildcard characters: False
```

### -Insertage
Insert an Age header into the response.
An Age header contains information about the age of the object, in seconds, as calculated by the integrated cache. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: YES
Accept pipeline input: False
Accept wildcard characters: False
```

### -Insertetag
Insert an ETag header in the response.
With ETag header insertion, the integrated cache does not serve full responses on repeat requests. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: YES
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cachecontrol
Insert a Cache-Control header into the response.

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

### -Quickabortsize
If the size of an object that is being downloaded is less than or equal to the quick abort value, and a client aborts during the download, the cache stops downloading the response.
If the object is larger than the quick abort size, the cache continues to download the response.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 28
Default value: 4194303
Accept pipeline input: False
Accept wildcard characters: False
```

### -Minressize
Minimum size of a response that can be cached in this content group. 
Default minimum response size is 0.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 29
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Maxressize
Maximum size of a response that can be cached in this content group.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 30
Default value: 80
Accept pipeline input: False
Accept wildcard characters: False
```

### -Memlimit
Maximum amount of memory that the cache can use.
The effective limit is based on the available memory of the Citrix ADC.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: 65536
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ignorereqcachinghdrs
Ignore Cache-Control and Pragma headers in the incoming request. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: YES
Accept pipeline input: False
Accept wildcard characters: False
```

### -Minhits
Number of hits that qualifies a response for storage in this content group.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 33
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Alwaysevalpolicies
Force policy evaluation for each response arriving from the origin server.
Cannot be set to YES if the Prefetch parameter is also set to YES. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 34
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Persistha
Setting persistHA to YES causes IC to save objects in contentgroup to Secondary node in HA deployment. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 35
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Pinned
Do not flush objects from this content group under memory pressure. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 36
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Lazydnsresolve
Perform DNS resolution for responses only if the destination IP address in the request does not match the destination IP address of the cached response. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 37
Default value: YES
Accept pipeline input: False
Accept wildcard characters: False
```

### -Hitselector
Selector for evaluating whether an object gets stored in a particular content group.
A selector is an abstraction for a collection of PIXL expressions.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 38
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Invalselector
Selector for invalidating objects in the content group.
A selector is an abstraction for a collection of PIXL expressions.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 39
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Type
The type of the content group. 
Possible values = HTTP, MYSQL, MSSQL

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 40
Default value: HTTP
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created cachecontentgroup item.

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
File Name : Invoke-ADCAddCachecontentgroup
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cache/cachecontentgroup/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

