# Invoke-ADCUnsetResponderparam

## SYNOPSIS
Unset Responder configuration Object.

## SYNTAX

```
Invoke-ADCUnsetResponderparam [[-undefaction] <Boolean>] [[-timeout] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for responser parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetResponderparam
```

An example how to unset responderparam configuration Object(s).

## PARAMETERS

### -undefaction
Action to perform when policy evaluation creates an UNDEF condition.
Available settings function as follows: 
* NOOP - Send the request to the protected server. 
* RESET - Reset the request and notify the user's browser, so that the user can resend the request. 
* DROP - Drop the request without sending a response to the user.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -timeout
Maximum time in milliseconds to allow for processing all the policies and their selected actions without interruption.
If the timeout is reached then the evaluation causes an UNDEF to be raised and no further processing is performed.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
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
File Name : Invoke-ADCUnsetResponderparam
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/responder/responderparam
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

