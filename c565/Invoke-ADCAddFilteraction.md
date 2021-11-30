# Invoke-ADCAddFilteraction

## SYNOPSIS
Add Filter configuration Object.

## SYNTAX

```
Invoke-ADCAddFilteraction [-Name] <String> [-Qual] <String> [[-Servicename] <String>] [[-Value] <String>]
 [[-Respcode] <Double>] [[-Page] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for filter action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddFilteraction -name <string> -qual <string>
```

An example how to add filteraction configuration Object(s).

## PARAMETERS

### -Name
Name for the filtering action.
Must begin with a letter, number, or the underscore character (_).
Other characters allowed, after the first character, are the hyphen (-), period (.) hash (#), space ( ), at sign (@), equals (=), and colon (:) characters.
Choose a name that helps identify the type of action.
The name of a filter action cannot be changed after it is created. 
CLI Users: If the name includes one or more spaces, enclose the name in double or single quotation marks (for example, "my action" or 'my action').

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

### -Qual
Qualifier, which is the action to be performed.
The qualifier cannot be changed after it is set.
The available options function as follows: 
ADD - Adds the specified HTTP header. 
RESET - Terminates the connection, sending the appropriate termination notice to the user's browser. 
FORWARD - Redirects the request to the designated service.
You must specify either a service name or a page, but not both. 
DROP - Silently deletes the request, without sending a response to the user's browser. 
CORRUPT - Modifies the designated HTTP header to prevent it from performing the function it was intended to perform, then sends the request/response to the server/browser. 
ERRORCODE.
Returns the designated HTTP error code to the user's browser (for example, 404, the standard HTTP code for a non-existent Web page). 
Possible values = reset, add, corrupt, forward, errorcode, drop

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

### -Servicename
Service to which to forward HTTP requests.
Required if the qualifier is FORWARD.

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

### -Value
String containing the header_name and header_value.
If the qualifier is ADD, specify \<header_name\>:\<header_value\>.
If the qualifier is CORRUPT, specify only the header_name.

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

### -Respcode
Response code to be returned for HTTP requests (for use with the ERRORCODE qualifier).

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

### -Page
HTML page to return for HTTP requests (For use with the ERRORCODE qualifier).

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

### -PassThru
Return details about the created filteraction item.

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
File Name : Invoke-ADCAddFilteraction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/filter/filteraction.md/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

