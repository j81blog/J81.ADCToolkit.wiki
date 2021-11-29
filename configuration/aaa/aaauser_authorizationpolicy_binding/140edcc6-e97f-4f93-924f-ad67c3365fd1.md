# Invoke-ADCAddAaauserauthorizationpolicybinding

## SYNOPSIS
Add AAA configuration Object.

## SYNTAX

```
Invoke-ADCAddAaauserauthorizationpolicybinding [-Username] <String> [[-Policy] <String>] [[-Priority] <Double>]
 [[-Type] <String>] [[-Gotopriorityexpression] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the authorizationpolicy that can be bound to aaauser.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddAaauserauthorizationpolicybinding -username <string>
```

An example how to add aaauser_authorizationpolicy_binding configuration Object(s).

## PARAMETERS

### -Username
User account to which to bind the policy.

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

### -Policy
The policy Name.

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

### -Priority
Integer specifying the priority of the policy.
A lower number indicates a higher priority.
Policies are evaluated in the order of their priority numbers.
Maximum value for default syntax policies is 2147483647 and for classic policies max priority is 64000.
.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Type
Bindpoint to which the policy is bound. 
Possible values = REQUEST, UDP_REQUEST, DNS_REQUEST, ICMP_REQUEST

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: REQUEST
Accept pipeline input: False
Accept wildcard characters: False
```

### -Gotopriorityexpression
Expression specifying the priority of the next policy which will get evaluated if the current policy rule evaluates to TRUE.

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

### -PassThru
Return details about the created aaauser_authorizationpolicy_binding item.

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
File Name : Invoke-ADCAddAaauserauthorizationpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/aaa/aaauser_authorizationpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

