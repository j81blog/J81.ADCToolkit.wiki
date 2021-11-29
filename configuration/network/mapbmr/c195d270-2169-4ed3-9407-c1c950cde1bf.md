# Invoke-ADCAddMapbmr

## SYNOPSIS
Add Network configuration Object.

## SYNTAX

```
Invoke-ADCAddMapbmr [-Name] <String> [-Ruleipv6prefix] <String> [[-Psidoffset] <Double>]
 [[-Eabitlength] <Double>] [[-Psidlength] <Double>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for MAP-T Basic Mapping rule resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddMapbmr -name <string> -ruleipv6prefix <string>
```

An example how to add mapbmr configuration Object(s).

## PARAMETERS

### -Name
Name for the Basic Mapping Rule.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the MAP Basic Mapping Rule is created.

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

### -Ruleipv6prefix
IPv6 prefix of Customer Edge(CE) device.MAP-T CE will send ipv6 packets with this ipv6 prefix as source ipv6 address prefix.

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

### -Psidoffset
Start bit position of Port Set Identifier(PSID) value in Embedded Address (EA) bits.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 6
Accept pipeline input: False
Accept wildcard characters: False
```

### -Eabitlength
The Embedded Address (EA) bit field encodes the CE-specific IPv4 address and port information.
The EA bit field, which is unique for a 
given Rule IPv6 prefix.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 16
Accept pipeline input: False
Accept wildcard characters: False
```

### -Psidlength
Length of Port Set IdentifierPort Set Identifier(PSID) in Embedded Address (EA) bits.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 8
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created mapbmr item.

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
File Name : Invoke-ADCAddMapbmr
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/mapbmr/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

