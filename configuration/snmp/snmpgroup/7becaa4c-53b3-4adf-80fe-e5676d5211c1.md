# Invoke-ADCDeleteSnmpgroup

## SYNOPSIS
Delete SNMP configuration Object.

## SYNTAX

```
Invoke-ADCDeleteSnmpgroup [-Name] <String> [[-Securitylevel] <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for SNMP group resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCDeleteSnmpgroup -Name <string>
```

An example how to delete snmpgroup configuration Object(s).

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

Required: False
Position: 3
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
File Name : Invoke-ADCDeleteSnmpgroup
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/snmp/snmpgroup/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

