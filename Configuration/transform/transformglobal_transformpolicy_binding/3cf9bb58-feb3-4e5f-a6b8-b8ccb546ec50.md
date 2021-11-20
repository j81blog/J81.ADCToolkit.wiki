---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCDeleteTransformglobaltransformpolicybinding

## SYNOPSIS
Delete Transform configuration Object.

## SYNTAX

```
Invoke-ADCDeleteTransformglobaltransformpolicybinding [[-Policyname] <String>] [[-Type] <String>]
 [[-Priority] <Double>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the transformpolicy that can be bound to transformglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCDeleteTransformglobaltransformpolicybinding
```

An example how to delete transformglobal_transformpolicy_binding configuration Object(s).

## PARAMETERS

### -Policyname
Name of the transform policy.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Type
Specifies the bind point to which to bind the policy.
Available settings function as follows: * REQ_OVERRIDE.
Request override.
Binds the policy to the priority request queue.
* REQ_DEFAULT.
Binds the policy to the default request queue.
* HTTPQUIC_REQ_OVERRIDE - Binds the policy to the HTTP_QUIC override request queue.
* HTTPQUIC_REQ_DEFAULT - Binds the policy to the HTTP_QUIC default request queue. 
Possible values = REQ_OVERRIDE, REQ_DEFAULT, HTTPQUIC_REQ_OVERRIDE, HTTPQUIC_REQ_DEFAULT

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
Specifies the priority of the policy.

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
File Name : Invoke-ADCDeleteTransformglobaltransformpolicybinding
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/transform/transformglobal_transformpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

