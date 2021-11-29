# Invoke-ADCAddSslvserversslpolicybinding

## SYNOPSIS
Add SSL configuration Object.

## SYNTAX

```
Invoke-ADCAddSslvserversslpolicybinding [-Vservername] <String> [[-Policyname] <String>] [[-Priority] <Double>]
 [[-Gotopriorityexpression] <String>] [[-Invoke] <Boolean>] [[-Labeltype] <String>] [[-Labelname] <String>]
 [[-Type] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the sslpolicy that can be bound to sslvserver.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddSslvserversslpolicybinding -vservername <string>
```

An example how to add sslvserver_sslpolicy_binding configuration Object(s).

## PARAMETERS

### -Vservername
Name of the SSL virtual server.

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

### -Policyname
The name of the SSL policy binding.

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
The priority of the policies bound to this SSL service.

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

### -Gotopriorityexpression
Expression specifying the priority of the next policy which will get evaluated if the current policy rule evaluates to TRUE.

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

### -Invoke
Invoke flag.
This attribute is relevant only for ADVANCED policies.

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

### -Labeltype
Type of policy label invocation. 
Possible values = vserver, service, policylabel

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Labelname
Name of the label to invoke if the current policy rule evaluates to TRUE.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Type
Bind point to which to bind the policy.
Possible Values: REQUEST, INTERCEPT_REQ and CLIENTHELLO_REQ.
These bindpoints mean: 1.
REQUEST: Policy evaluation will be done at appplication above SSL.
This bindpoint is default and is used for actions based on clientauth and client cert.
2.
INTERCEPT_REQ: Policy evaluation will be done during SSL handshake to decide whether to intercept or not.
Actions allowed with this type are: INTERCEPT, BYPASS and RESET.
3.
CLIENTHELLO_REQ: Policy evaluation will be done during handling of Client Hello Request.
Action allowed with this type is: RESET, FORWARD and PICKCACERTGRP. 
Possible values = INTERCEPT_REQ, REQUEST, CLIENTHELLO_REQ

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: REQUEST
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created sslvserver_sslpolicy_binding item.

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
File Name : Invoke-ADCAddSslvserversslpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslvserver_sslpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

