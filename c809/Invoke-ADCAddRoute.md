# Invoke-ADCAddRoute

## SYNOPSIS
Add Network configuration Object.

## SYNTAX

```
Invoke-ADCAddRoute [-Network] <String> [-Netmask] <String> [[-Gateway] <String>] [[-Vlan] <Double>]
 [[-Cost] <Double>] [[-Td] <Double>] [[-Distance] <Double>] [[-Cost1] <Double>] [[-Weight] <Double>]
 [[-Advertise] <String>] [[-Protocol] <String[]>] [[-Msr] <String>] [[-Monitor] <String>]
 [[-Ownergroup] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for route resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddRoute -network <string> -netmask <string>
```

An example how to add route configuration Object(s).

## PARAMETERS

### -Network
IPv4 network address for which to add a route entry in the routing table of the Citrix ADC.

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

### -Netmask
The subnet mask associated with the network address.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Gateway
IP address of the gateway for this route.
Can be either the IP address of the gateway, or can be null to specify a null interface route.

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

### -Vlan
VLAN as the gateway for this route.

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

### -Cost
Positive integer used by the routing algorithms to determine preference for using this route.
The lower the cost, the higher the preference.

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

### -Td
Integer value that uniquely identifies the traffic domain in which you want to configure the entity.
If you do not specify an ID, the entity becomes part of the default traffic domain, which has an ID of 0.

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

### -Distance
Administrative distance of this route, which determines the preference of this route over other routes, with same destination, from different routing protocols.
A lower value is preferred.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 1
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cost1
The cost of a route is used to compare routes of the same type.
The route having the lowest cost is the most preferred route.
Possible values: 0 through 65535.
Default: 0.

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

### -Weight
Positive integer used by the routing algorithms to determine preference for this route over others of equal cost.
The lower the weight, the higher the preference.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: 1
Accept pipeline input: False
Accept wildcard characters: False
```

### -Advertise
Advertise this route. 
Possible values = DISABLED, ENABLED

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

### -Protocol
Routing protocol used for advertising this route. 
Possible values = OSPF, ISIS, RIP, BGP

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: ADV_ROUTE_FLAGS
Accept pipeline input: False
Accept wildcard characters: False
```

### -Msr
Monitor this route using a monitor of type ARP or PING. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Monitor
Name of the monitor, of type ARP or PING, configured on the Citrix ADC to monitor this route.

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

### -Ownergroup
The owner node group in a Cluster for this route.
If owner node group is not specified then the route is treated as Striped route.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: DEFAULT_NG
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
File Name : Invoke-ADCAddRoute
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/route/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

