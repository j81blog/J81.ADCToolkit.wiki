# Invoke-ADCUnsetGslbservicegroup

## SYNOPSIS
Unset Global Server Load Balancing configuration Object.

## SYNTAX

```
Invoke-ADCUnsetGslbservicegroup [[-Servicegroupname] <String>] [[-servername] <Boolean>] [[-port] <Boolean>]
 [[-weight] <Boolean>] [[-hashid] <Boolean>] [[-publicip] <Boolean>] [[-publicport] <Boolean>]
 [[-siteprefix] <Boolean>] [[-maxclient] <Boolean>] [[-cip] <Boolean>] [[-clttimeout] <Boolean>]
 [[-svrtimeout] <Boolean>] [[-maxbandwidth] <Boolean>] [[-monthreshold] <Boolean>] [[-appflowlog] <Boolean>]
 [[-sitepersistence] <Boolean>] [[-monitor_name_svc] <Boolean>] [[-dup_weight] <Boolean>]
 [[-healthmonitor] <Boolean>] [[-cipheader] <Boolean>] [[-downstateflush] <Boolean>] [[-comment] <Boolean>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for GSLB service group resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetGslbservicegroup -servicegroupname <string>
```

An example how to unset gslbservicegroup configuration Object(s).

## PARAMETERS

### -Servicegroupname
Name of the GSLB service group.
Must begin with an ASCII alphabetic or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Can be changed after the name is created.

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

### -servername
Name of the server to which to bind the service group.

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

### -port
Server port number. 
* in CLI is represented as 65535 in NITRO API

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

### -weight
Weight to assign to the servers in the service group.
Specifies the capacity of the servers relative to the other servers in the load balancing configuration.
The higher the weight, the higher the percentage of requests sent to the service.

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

### -hashid
The hash identifier for the service.
This must be unique for each service.
This parameter is used by hash based load balancing methods.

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

### -publicip
The public IP address that a NAT device translates to the GSLB service's private IP address.
Optional.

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

### -publicport
The public port associated with the GSLB service's public IP address.
The port is mapped to the service's private port number.
Applicable to the local GSLB service.
Optional.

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

### -siteprefix
The site's prefix string.
When the GSLB service group is bound to a GSLB virtual server, a GSLB site domain is generated internally for each bound serviceitem-domain pair by concatenating the site prefix of the service item and the name of the domain.
If the special string NONE is specified, the site-prefix string is unset.
When implementing HTTP redirect site persistence, the Citrix ADC redirects GSLB requests to GSLB services by using their site domains.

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

### -maxclient
Maximum number of simultaneous open connections for the GSLB service group.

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

### -cip
Insert the Client IP header in requests forwarded to the GSLB service. 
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

### -clttimeout
Time, in seconds, after which to terminate an idle client connection.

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

### -svrtimeout
Time, in seconds, after which to terminate an idle server connection.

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

### -maxbandwidth
Maximum bandwidth, in Kbps, allocated for all the services in the GSLB service group.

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

### -monthreshold
Minimum sum of weights of the monitors that are bound to this GSLB service.
Used to determine whether to mark a GSLB service as UP or DOWN.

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

### -appflowlog
Enable logging of AppFlow information for the specified GSLB service group. 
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

### -sitepersistence
Use cookie-based site persistence.
Applicable only to HTTP and SSL non-autoscale enabled GSLB servicegroups. 
Possible values = ConnectionProxy, HTTPRedirect, NONE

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

### -monitor_name_svc
Name of the monitor bound to the GSLB service group.
Used to assign a weight to the monitor.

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

### -dup_weight
weight of the monitor that is bound to GSLB servicegroup.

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

### -healthmonitor
Monitor the health of this GSLB service.Available settings function are as follows: 
YES - Send probes to check the health of the GSLB service. 
NO - Do not send probes to check the health of the GSLB service.
With the NO option, the appliance shows the service as UP at all times. 
Possible values = YES, NO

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

### -cipheader
Name of the HTTP header whose value must be set to the IP address of the client.
Used with the Client IP parameter.
If client IP insertion is enabled, and the client IP header is not specified, the value of Client IP Header parameter or the value set by the set ns config command is used as client's IP header name.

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

### -downstateflush
Flush all active transactions associated with all the services in the GSLB service group whose state transitions from UP to DOWN.
Do not enable this option for applications that must complete their transactions. 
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

### -comment
Any information about the GSLB service group.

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
File Name : Invoke-ADCUnsetGslbservicegroup
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/gslb/gslbservicegroup
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

