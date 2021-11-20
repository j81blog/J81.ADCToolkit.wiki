---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCAddDnspolicy64

## SYNOPSIS
Add Domain Name Service configuration Object.

## SYNTAX

```
Invoke-ADCAddDnspolicy64 [-Name] <String> [-Rule] <String> [[-Action] <String>] [-PassThru] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for dns64 policy resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddDnspolicy64 -name <string> -rule <string>
```

An example how to add dnspolicy64 configuration Object(s).

## PARAMETERS

### -Name
Name for the DNS64 policy.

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

### -Rule
Expression against which DNS traffic is evaluated. 
Note: 
* On the command line interface, if the expression includes blank spaces, the entire expression must be enclosed in double quotation marks. 
* If the expression itself includes double quotation marks, you must escape the quotations by using the character. 
* Alternatively, you can use single quotation marks to enclose the rule, in which case you do not have to escape the double quotation marks. 
Example: CLIENT.IP.SRC.IN_SUBENT(23.34.0.0/16).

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

### -Action
Name of the DNS64 action to perform when the rule evaluates to TRUE.
The built in actions function as follows: 
* A default dns64 action with prefix \<default prefix\> and mapped and exclude are any 
You can create custom actions by using the add dns action command in the CLI or the DNS64 \> Actions \> Create DNS64 Action dialog box in the Citrix ADC configuration utility.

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

### -PassThru
Return details about the created dnspolicy64 item.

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
File Name : Invoke-ADCAddDnspolicy64
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/dns/dnspolicy64/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

