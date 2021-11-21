# Invoke-ADCAddResponderaction

## SYNOPSIS
Add Responder configuration Object.

## SYNTAX

```
Invoke-ADCAddResponderaction [-Name] <String> [-Type] <String> [[-Target] <String>] [[-Htmlpage] <String>]
 [[-Bypasssafetycheck] <String>] [[-Comment] <String>] [[-Responsestatuscode] <Double>]
 [[-Reasonphrase] <String>] [[-Headers] <String[]>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for responder action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddResponderaction -name <string> -type <string>
```

An example how to add responderaction configuration Object(s).

## PARAMETERS

### -Name
Name for the responder action.
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.) hash (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Can be changed after the responder policy is added.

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

### -Type
Type of responder action.
Available settings function as follows: 
* respondwith \<target\> - Respond to the request with the expression specified as the target. 
* respondwithhtmlpage - Respond to the request with the uploaded HTML page object specified as the target. 
* redirect - Redirect the request to the URL specified as the target. 
* sqlresponse_ok - Send an SQL OK response. 
* sqlresponse_error - Send an SQL ERROR response. 
Possible values = noop, respondwith, redirect, respondwithhtmlpage, sqlresponse_ok, sqlresponse_error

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

### -Target
Expression specifying what to respond with.
Typically a URL for redirect policies or a default-syntax expression.
In addition to Citrix ADC default-syntax expressions that refer to information in the request, a stringbuilder expression can contain text and HTML, and simple escape codes that define new lines and paragraphs.
Enclose each stringbuilder expression element (either a Citrix ADC default-syntax expression or a string) in double quotation marks.
Use the plus (+) character to join the elements.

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

### -Htmlpage
For respondwithhtmlpage policies, name of the HTML page object to use as the response.
You must first import the page object.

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

### -Bypasssafetycheck
Bypass the safety check, allowing potentially unsafe expressions.
An unsafe expression in a response is one that contains references to request elements that might not be present in all requests.
If a response refers to a missing request element, an empty string is used instead. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Comment
Comment.
Any type of information about this responder action.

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

### -Responsestatuscode
HTTP response status code, for example 200, 302, 404, etc.
The default value for the redirect action type is 302 and for respondwithhtmlpage is 200.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Reasonphrase
Expression specifying the reason phrase of the HTTP response.
The reason phrase may be a string literal with quotes or a PI expression.
For example: "Invalid URL: " + HTTP.REQ.URL.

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

### -Headers
One or more headers to insert into the HTTP response.
Each header is specified as "name(expr)", where expr is an expression that is evaluated at runtime to provide the value for the named header.
You can configure a maximum of eight headers for a responder action.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created responderaction item.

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
File Name : Invoke-ADCAddResponderaction
Version   : v2111.2111
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/responder/responderaction/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

