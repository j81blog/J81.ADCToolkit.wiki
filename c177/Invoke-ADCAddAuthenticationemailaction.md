# Invoke-ADCAddAuthenticationemailaction

## SYNOPSIS
Add Authentication configuration Object.

## SYNTAX

```
Invoke-ADCAddAuthenticationemailaction [-Name] <String> [-Username] <String> [-Password] <String>
 [-Serverurl] <String> [[-Content] <String>] [[-Defaultauthenticationgroup] <String>] [[-Timeout] <Double>]
 [[-Type] <String>] [[-Emailaddress] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Email entity resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddAuthenticationemailaction -name <string> -username <string> -password <string> -serverurl <string>
```

An example how to add authenticationemailaction configuration Object(s).

## PARAMETERS

### -Name
Name for the new email action.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after an action is created.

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

### -Username
Username/Clientid/EmailID to be used to authenticate to the server.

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

### -Password
Password/Clientsecret to use when authenticating to the server.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Serverurl
Address of the server that delivers the message.
It is fully qualified fqdn such as http(s):// or smtp(s):// for http and smtp protocols respectively.
For SMTP, the port number is mandatory like smtps://smtp.example.com:25.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Content
Content to be delivered to the user.
"$code" string within the content will be replaced with the actual one-time-code to be sent.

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

### -Defaultauthenticationgroup
This is the group that is added to user sessions that match current IdP policy.
It can be used in policies to identify relying party trust.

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

### -Timeout
Time after which the code expires.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 180
Accept pipeline input: False
Accept wildcard characters: False
```

### -Type
Type of the email action.
Default type is SMTP. 
Possible values = SMTP, ATHENA

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: SMTP
Accept pipeline input: False
Accept wildcard characters: False
```

### -Emailaddress
An optional expression that yields user's email.
When not configured, user's default mail address would be used.
When configured, result of this expression is used as destination email address.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created authenticationemailaction item.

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
File Name : Invoke-ADCAddAuthenticationemailaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationemailaction/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

