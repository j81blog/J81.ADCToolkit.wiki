# Invoke-ADCAddClusternode

## SYNOPSIS
Add cluster configuration Object.

## SYNTAX

```
Invoke-ADCAddClusternode [-Nodeid] <Double> [-Ipaddress] <String> [[-State] <String>] [[-Backplane] <String>]
 [[-Priority] <Double>] [[-Nodegroup] <String>] [[-Delay] <Double>] [[-Tunnelmode] <String>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for cluster node resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddClusternode -nodeid <double> -ipaddress <string>
```

An example how to add clusternode configuration Object(s).

## PARAMETERS

### -Nodeid
Unique number that identifies the cluster node.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ipaddress
Citrix ADC IP (NSIP) address of the appliance to add to the cluster.
Must be an IPv4 address.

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

### -State
Admin state of the cluster node.
The available settings function as follows: 
ACTIVE - The node serves traffic. 
SPARE - The node does not serve traffic unless an ACTIVE node goes down. 
PASSIVE - The node does not serve traffic, unless you change its state.
PASSIVE state is useful during temporary maintenance activities in which you want the node to take part in the consensus protocol but not to serve traffic. 
Possible values = ACTIVE, SPARE, PASSIVE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: PASSIVE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Backplane
Interface through which the node communicates with the other nodes in the cluster.
Must be specified in the three-tuple form n/c/u, where n represents the node ID and c/u refers to the interface on the appliance.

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

### -Priority
Preference for selecting a node as the configuration coordinator.
The node with the lowest priority value is selected as the configuration coordinator. 
When the current configuration coordinator goes down, the node with the next lowest priority is made the new configuration coordinator.
When the original node comes back up, it will preempt the new configuration coordinator and take over as the configuration coordinator. 
Note: When priority is not configured for any of the nodes or if multiple nodes have the same priority, the cluster elects one of the nodes as the configuration coordinator.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 31
Accept pipeline input: False
Accept wildcard characters: False
```

### -Nodegroup
The default node group in a Cluster system.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: DEFAULT_NG
Accept pipeline input: False
Accept wildcard characters: False
```

### -Delay
Applicable for Passive node and node becomes passive after this timeout (in minutes).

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

### -Tunnelmode
To set the tunnel mode. 
Possible values = NONE, GRE, UDP

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: NONE
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created clusternode item.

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
File Name : Invoke-ADCAddClusternode
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cluster/clusternode/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

