# Invoke-ADCUnsetNsicapprofile

## SYNOPSIS
Unset NS configuration Object.

## SYNTAX

```
Invoke-ADCUnsetNsicapprofile [[-Name] <String>] [[-preview] <Boolean>] [[-previewlength] <Boolean>]
 [[-hostheader] <Boolean>] [[-useragent] <Boolean>] [[-queryparams] <Boolean>]
 [[-connectionkeepalive] <Boolean>] [[-allow204] <Boolean>] [[-inserticapheaders] <Boolean>]
 [[-inserthttprequest] <Boolean>] [[-reqtimeout] <Boolean>] [[-reqtimeoutaction] <Boolean>]
 [[-logaction] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for ICAP profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetNsicapprofile -name <string>
```

An example how to unset nsicapprofile configuration Object(s).

## PARAMETERS

### -Name
Name for an ICAP profile.
Must begin with a letter, number, or the underscore \\(_\\) character.
Other characters allowed, after the first character, are the hyphen \\(-\\), period \\(.\\), hash \\(\#\\), space \\( \\), at \\(@\\), colon \\(:\\), and equal \\(=\\) characters.
The name of a ICAP profile cannot be changed after it is created. 
CLI Users: If the name includes one or more spaces, enclose the name in double or single quotation marks \\(for example, "my icap profile" or 'my icap profile'\\).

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

### -preview
Enable or Disable preview header with ICAP request.
This feature allows an ICAP server to see the beginning of a transaction, then decide if it wants to opt-out of the transaction early instead of receiving the remainder of the request message. 
Possible values = ENABLED, DISABLED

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

### -previewlength
Value of Preview Header field.
Citrix ADC uses the minimum of this set value and the preview size received on OPTIONS response.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -hostheader
ICAP Host Header.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -useragent
ICAP User Agent Header String.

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

### -queryparams
Query parameters to be included with ICAP request URI.
Entered values should be in arg=value format.
For more than one parameters, add ; separated values.
e.g.: arg1=val1;arg2=val2.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -connectionkeepalive
If enabled, Citrix ADC keeps the ICAP connection alive after a transaction to reuse it to send next ICAP request. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -allow204
Enable or Disable sending Allow: 204 header in ICAP request. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -inserticapheaders
Insert custom ICAP headers in the ICAP request to send to ICAP server.
The headers can be static or can be dynamically constructed using PI Policy Expression.
For example, to send static user agent and Client's IP address, the expression can be specified as "User-Agent: NS-ICAP-Client/V1.0\r\nX-Client-IP: "+CLIENT.IP.SRC+"\r\n". 
The Citrix ADC does not check the validity of the specified header name-value.
You must manually validate the specified header syntax.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -inserthttprequest
Exact HTTP request, in the form of an expression, which the Citrix ADC encapsulates and sends to the ICAP server.
If you set this parameter, the ICAP request is sent using only this header.
This can be used when the HTTP header is not available to send or ICAP server only needs part of the incoming HTTP request.
The request expression is constrained by the feature for which it is used. 
The Citrix ADC does not check the validity of this request.
You must manually validate the request.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -reqtimeout
Time, in seconds, within which the remote server should respond to the ICAP-request.
If the Netscaler does not receive full response with this time, the specified request timeout action is performed.
Zero value disables this timeout functionality.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -reqtimeoutaction
Name of the action to perform if the Vserver/Server representing the remote service does not respond with any response within the timeout value configured.
The Supported actions are 
* BYPASS - This Ignores the remote server response and sends the request/response to Client/Server. 
* If the ICAP response with Encapsulated headers is not received within the request-timeout value configured, this Ignores the remote ICAP server response and sends the Full request/response to Server/Client. 
* RESET - Reset the client connection by closing it.
The client program, such as a browser, will handle this and may inform the user.
The client may then resend the request if desired. 
* DROP - Drop the request without sending a response to the user. 
Possible values = BYPASS, DROP, RESET

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -logaction
Name of the audit message action which would be evaluated on receiving the ICAP response to emit the logs.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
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
File Name : Invoke-ADCUnsetNsicapprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsicapprofile
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

