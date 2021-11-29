# Invoke-ADCUnsetAppqoeaction

## SYNOPSIS
Unset Appqoe configuration Object.

## SYNTAX

```
Invoke-ADCUnsetAppqoeaction [[-Name] <String>] [[-priority] <Boolean>] [[-altcontentsvcname] <Boolean>]
 [[-altcontentpath] <Boolean>] [[-polqdepth] <Boolean>] [[-priqdepth] <Boolean>] [[-maxconn] <Boolean>]
 [[-delay] <Boolean>] [[-dosaction] <Boolean>] [[-tcpprofile] <Boolean>] [[-retryonreset] <Boolean>]
 [[-retryontimeout] <Boolean>] [[-numretries] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for AppQoS action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetAppqoeaction -name <string>
```

An example how to unset appqoeaction configuration Object(s).

## PARAMETERS

### -Name
Name for the AppQoE action.
Must begin with a letter, number, or the underscore symbol (_).
Other characters allowed, after the first character, are the hyphen (-), period (.) hash (#), space ( ), at (@), equals (=), and colon (:) characters.
This is a mandatory argument.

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

### -priority
Priority for queuing the request.
If server resources are not available for a request that matches the configured rule, this option specifies a priority for queuing the request until the server resources are available again.
If priority is not configured then Lowest priority will be used to queue the request. 
Possible values = HIGH, MEDIUM, LOW, LOWEST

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

### -altcontentsvcname
Name of the alternative content service to be used in the ACS.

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

### -altcontentpath
Path to the alternative content service to be used in the ACS.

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

### -polqdepth
Policy queue depth threshold value.
When the policy queue size (number of requests queued for the policy binding this action is attached to) increases to the specified polqDepth value, subsequent requests are dropped to the lowest priority level.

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

### -priqdepth
Queue depth threshold value per priorirty level.
If the queue size (number of requests in the queue of that particular priorirty) on the virtual server to which this policy is bound, increases to the specified qDepth value, subsequent requests are dropped to the lowest priority level.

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

### -maxconn
Maximum number of concurrent connections that can be open for requests that matches with rule.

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

### -delay
Delay threshold, in microseconds, for requests that match the policy's rule.
If the delay statistics gathered for the matching request exceed the specified delay, configured action triggered for that request, if there is no action then requests are dropped to the lowest priority level.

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

### -dosaction
DoS Action to take when vserver will be considered under DoS attack and corresponding rule matches.
Mandatory if AppQoE actions are to be used for DoS attack prevention. 
Possible values = SimpleResponse, HICResponse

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

### -tcpprofile
Bind TCP Profile based on L2/L3/L7 parameters.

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

### -retryonreset
Retry on TCP Reset. 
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

### -retryontimeout
Retry on request Timeout(in millisec) upon sending request to backend servers.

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

### -numretries
Retry count.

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
File Name : Invoke-ADCUnsetAppqoeaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appqoe/appqoeaction
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

