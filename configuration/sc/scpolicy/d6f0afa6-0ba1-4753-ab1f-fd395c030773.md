# Invoke-ADCUpdateScpolicy

## SYNOPSIS
Update Sure Connect configuration Object.

## SYNTAX

```
Invoke-ADCUpdateScpolicy [-Name] <String> [[-Url] <String>] [[-Rule] <String>] [[-Delay] <Double>]
 [[-Maxconn] <Double>] [[-Action] <String>] [[-Altcontentsvcname] <String>] [[-Altcontentpath] <String>]
 [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for SureConnect policy resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateScpolicy -name <string>
```

An example how to update scpolicy configuration Object(s).

## PARAMETERS

### -Name
Name for the policy.
Must begin with an ASCII alphabetic or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.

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

### -Url
URL against which to match incoming client request.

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

### -Rule
Expression against which the traffic is evaluated. 
Maximum length of a string literal in the expression is 255 characters.
A longer string can be split into smaller strings of up to 255 characters each, and the smaller strings concatenated with the + operator.
For example, you can create a 500-character string as follows: '"\<string of 255 characters\>" + "\<string of 245 characters\>"' 
The following requirements apply only to the Citrix ADC CLI: 
* If the expression includes one or more spaces, enclose the entire expression in double quotation marks. 
* If the expression itself includes double quotation marks, escape the quotations by using the character. 
* Alternatively, you can use single quotation marks to enclose the rule, in which case you do not have to escape the double quotation marks.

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

### -Delay
Delay threshold, in microseconds, for requests that match the policy's URL or rule.
If the delay statistics gathered for the matching request exceed the specified delay, SureConnect is triggered for that request.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Maxconn
Maximum number of concurrent connections that can be open for requests that match the policy's URL or rule.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Action
Action to be taken when the delay or maximum-connections threshold is reached.
Available settings function as follows: 
ACS - Serve content from an alternative content service. 
NS - Serve alternative content from the Citrix ADC. 
NO ACTION - Serve no alternative content.
However, delay statistics are still collected for the configured URLs, and, if the Maximum Client Connections parameter is set, the number of connections is limited to the value specified by that parameter.
(However, alternative content is not served even if the maxConn threshold is met). 
Possible values = ACS, NS, NOACTION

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

### -Altcontentsvcname
Name of the alternative content service to be used in the ACS action.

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

### -Altcontentpath
Path to the alternative content service to be used in the ACS action.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created scpolicy item.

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
File Name : Invoke-ADCUpdateScpolicy
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/sc/scpolicy.md/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

