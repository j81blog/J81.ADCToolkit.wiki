# Invoke-ADCUnsetRewriteparam

## SYNOPSIS
Unset Rewrite configuration Object.

## SYNTAX

```
Invoke-ADCUnsetRewriteparam [[-undefaction] <Boolean>] [[-timeout] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for rewrite parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetRewriteparam
```

An example how to unset rewriteparam configuration Object(s).

## PARAMETERS

### -undefaction
Action to perform if the result of policy evaluation is undefined (UNDEF).
An UNDEF event indicates an error condition in evaluating the expression. 
Available settings function as follows: 
* NOREWRITE - Do not modify the message. 
* RESET - Reset the connection and notify the user's browser, so that the user can resend the request. 
* DROP - Drop the message without sending a response to the user.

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
Note that some rewrites may have already been performed.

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
File Name : Invoke-ADCUnsetRewriteparam
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/rewrite/rewriteparam
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

