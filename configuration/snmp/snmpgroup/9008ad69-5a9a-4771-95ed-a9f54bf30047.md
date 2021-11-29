# Invoke-ADCUpdateSnmpgroup

## SYNOPSIS
Update SNMP configuration Object.

## SYNTAX

```
Invoke-ADCUpdateSnmpgroup [-Name] <String> [-Securitylevel] <String> [-Readviewname] <String> [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for SNMP group resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateSnmpgroup -name <string> -securitylevel <string> -readviewname <string>
```

An example how to update snmpgroup configuration Object(s).

## PARAMETERS

### -Name
Name for the SNMPv3 group.
Can consist of 1 to 31 characters that include uppercase and lowercase letters, numbers, and the hyphen (-), period (.) pound (#), space ( ), at sign (@), equals (=), colon (:), and underscore (_) characters.
You should choose a name that helps identify the SNMPv3 group.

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

### -Securitylevel
Security level required for communication between the Citrix ADC and the SNMPv3 users who belong to the group.
Specify one of the following options: 
noAuthNoPriv.
Require neither authentication nor encryption. 
authNoPriv.
Require authentication but no encryption. 
authPriv.
Require authentication and encryption. 
Note: If you specify authentication, you must specify an encryption algorithm when you assign an SNMPv3 user to the group.
If you also specify encryption, you must assign both an authentication and an encryption algorithm for each group member. 
Possible values = noAuthNoPriv, authNoPriv, authPriv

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

### -Readviewname
Name of the configured SNMPv3 view that you want to bind to this SNMPv3 group.
An SNMPv3 user bound to this group can access the subtrees that are bound to this SNMPv3 view as type INCLUDED, but cannot access the ones that are type EXCLUDED.
If the Citrix ADC has multiple SNMPv3 view entries with the same name, all such entries are associated with the SNMPv3 group.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
Default value: None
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
File Name : Invoke-ADCUpdateSnmpgroup
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/snmp/snmpgroup/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

