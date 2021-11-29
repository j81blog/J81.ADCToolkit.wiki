# Invoke-ADCUpdateVrid6

## SYNOPSIS
Update Network configuration Object.

## SYNTAX

```
Invoke-ADCUpdateVrid6 [-Id] <Double> [[-Priority] <Double>] [[-Preemption] <String>] [[-Sharing] <String>]
 [[-Tracking] <String>] [[-Preemptiondelaytimer] <Double>] [[-Trackifnumpriority] <Double>]
 [[-Ownernode] <Double>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Virtual Router ID for IPv6 resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateVrid6 -id <double>
```

An example how to update vrid6 configuration Object(s).

## PARAMETERS

### -Id
Integer value that uniquely identifies a VMAC6 address.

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

### -Priority
Base priority (BP), in an active-active mode configuration, which ordinarily determines the master VIP address.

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

### -Preemption
In an active-active mode configuration, make a backup VIP address the master if its priority becomes higher than that of a master VIP address bound to this VMAC address. 
If you disable pre-emption while a backup VIP address is the master, the backup VIP address remains master until the original master VIP's priority becomes higher than that of the current master. 
Possible values = ENABLED, DISABLED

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

### -Sharing
In an active-active mode configuration, enable the backup VIP address to process any traffic instead of dropping it. 
Possible values = ENABLED, DISABLED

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

### -Tracking
The effective priority (EP) value, relative to the base priority (BP) value in an active-active mode configuration.
When EP is set to a value other than None, it is EP, not BP, which determines the master VIP address. 
Available settings function as follows: 
* NONE - No tracking.
EP = BP 
* ALL - If the status of all virtual servers is UP, EP = BP.
Otherwise, EP = 0. 
* ONE - If the status of at least one virtual server is UP, EP = BP.
Otherwise, EP = 0. 
* PROGRESSIVE - If the status of all virtual servers is UP, EP = BP.
If the status of all virtual servers is DOWN, EP = 0.
Otherwise EP = BP (1 - K/N), where N is the total number of virtual servers associated with the VIP address and K is the number of virtual servers for which the status is DOWN. 
Default: NONE. 
Possible values = NONE, ONE, ALL, PROGRESSIVE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Preemptiondelaytimer
Preemption delay time in seconds, in an active-active configuration.
If any high priority node will come in network, it will wait for these many seconds before becoming master.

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

### -Trackifnumpriority
Priority by which the Effective priority will be reduced if any of the tracked interfaces goes down in an active-active configuration.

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

### -Ownernode
In a cluster setup, assign a cluster node as the owner of this VMAC address for IP based VRRP configuration.
If no owner is configured, ow ner node is displayed as ALL and one node is dynamically elected as the owner.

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

### -PassThru
Return details about the created vrid6 item.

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
File Name : Invoke-ADCUpdateVrid6
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/vrid6/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

