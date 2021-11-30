# Invoke-ADCAddVxlan

## SYNOPSIS
Add Network configuration Object.

## SYNTAX

```
Invoke-ADCAddVxlan [-Id] <Double> [[-Vlan] <Double>] [[-Port] <Int32>] [[-Dynamicrouting] <String>]
 [[-Ipv6dynamicrouting] <String>] [[-Type] <String>] [[-Protocol] <String>] [[-Innervlantagging] <String>]
 [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for "VXLAN" resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddVxlan -id <double>
```

An example how to add vxlan configuration Object(s).

## PARAMETERS

### -Id
A positive integer, which is also called VXLAN Network Identifier (VNI), that uniquely identifies a VXLAN.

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

### -Vlan
ID of VLANs whose traffic is allowed over this VXLAN.
If you do not specify any VLAN IDs, the Citrix ADC allows traffic of all VLANs that are not part of any other VXLANs.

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

### -Port
Specifies UDP destination port for VXLAN packets.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 4789
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dynamicrouting
Enable dynamic routing on this VXLAN. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ipv6dynamicrouting
Enable all IPv6 dynamic routing protocols on this VXLAN.
Note: For the ENABLED setting to work, you must configure IPv6 dynamic routing protocols from the VTYSH command line. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Type
VXLAN encapsulation type.
VXLAN, VXLANGPE. 
Possible values = VXLAN, VXLANGPE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: VXLAN
Accept pipeline input: False
Accept wildcard characters: False
```

### -Protocol
VXLAN-GPE next protocol.
RESERVED, IPv4, IPv6, ETHERNET, NSH. 
Possible values = IPv4, IPv6, ETHERNET, NSH

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: ETHERNET
Accept pipeline input: False
Accept wildcard characters: False
```

### -Innervlantagging
Specifies whether Citrix ADC should generate VXLAN packets with inner VLAN tag. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created vxlan item.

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
File Name : Invoke-ADCAddVxlan
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/vxlan/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

