# Invoke-ADCAddClusternodegroup

## SYNOPSIS
Add cluster configuration Object.

## SYNTAX

```
Invoke-ADCAddClusternodegroup [-Name] <String> [[-Strict] <String>] [[-Sticky] <String>] [[-State] <String>]
 [[-Priority] <Double>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Node group object type resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddClusternodegroup -name <string>
```

An example how to add clusternodegroup configuration Object(s).

## PARAMETERS

### -Name
Name of the nodegroup.
The name uniquely identifies the nodegroup on the cluster.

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

### -Strict
Specifies whether cluster nodes, that are not part of the nodegroup, will be used as backup for the nodegroup. 
* Enabled - When one of the nodes goes down, no other cluster node is picked up to replace it.
When the node comes up, it will continue being part of the nodegroup. 
* Disabled - When one of the nodes goes down, a non-nodegroup cluster node is picked up and acts as part of the nodegroup.
When the original node of the nodegroup comes up, the backup node will be replaced. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sticky
Only one node can be bound to nodegroup with this option enabled.
It specifies whether to prempt the traffic for the entities bound to nodegroup when owner node goes down and rejoins the cluster. 
* Enabled - When owner node goes down, backup node will become the owner node and takes the traffic for the entities bound to the nodegroup.
When bound node rejoins the cluster, traffic for the entities bound to nodegroup will not be steered back to this bound node.
Current owner will have the ownership till it goes down. 
* Disabled - When one of the nodes goes down, a non-nodegroup cluster node is picked up and acts as part of the nodegroup.
When the original node of the nodegroup comes up, the backup node will be replaced. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -State
State of the nodegroup.
All the nodes binding to this nodegroup must have the same state.
ACTIVE/SPARE/PASSIVE. 
Possible values = ACTIVE, SPARE, PASSIVE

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
Priority of Nodegroup.
This priority is used for all the nodes bound to the nodegroup for Nodegroup selection.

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

### -PassThru
Return details about the created clusternodegroup item.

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
File Name : Invoke-ADCAddClusternodegroup
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cluster/clusternodegroup/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

