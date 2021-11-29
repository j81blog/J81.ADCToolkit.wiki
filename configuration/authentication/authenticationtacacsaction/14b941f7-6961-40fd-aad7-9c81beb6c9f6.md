# Invoke-ADCUnsetAuthenticationtacacsaction

## SYNOPSIS
Unset Authentication configuration Object.

## SYNTAX

```
Invoke-ADCUnsetAuthenticationtacacsaction [[-Name] <String>] [[-serverip] <Boolean>] [[-serverport] <Boolean>]
 [[-authtimeout] <Boolean>] [[-tacacssecret] <Boolean>] [[-authorization] <Boolean>] [[-accounting] <Boolean>]
 [[-auditfailedcmds] <Boolean>] [[-groupattrname] <Boolean>] [[-defaultauthenticationgroup] <Boolean>]
 [[-attribute1] <Boolean>] [[-attribute2] <Boolean>] [[-attribute3] <Boolean>] [[-attribute4] <Boolean>]
 [[-attribute5] <Boolean>] [[-attribute6] <Boolean>] [[-attribute7] <Boolean>] [[-attribute8] <Boolean>]
 [[-attribute9] <Boolean>] [[-attribute10] <Boolean>] [[-attribute11] <Boolean>] [[-attribute12] <Boolean>]
 [[-attribute13] <Boolean>] [[-attribute14] <Boolean>] [[-attribute15] <Boolean>] [[-attribute16] <Boolean>]
 [[-attributes] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for TACACS action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetAuthenticationtacacsaction -name <string>
```

An example how to unset authenticationtacacsaction configuration Object(s).

## PARAMETERS

### -Name
Name for the TACACS+ profile (action). 
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.) pound (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after TACACS profile is created.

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

### -serverip
IP address assigned to the TACACS+ server.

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

### -serverport
Port number on which the TACACS+ server listens for connections.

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

### -authtimeout
Number of seconds the Citrix ADC waits for a response from the TACACS+ server.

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

### -tacacssecret
Key shared between the TACACS+ server and the Citrix ADC. 
Required for allowing the Citrix ADC to communicate with the TACACS+ server.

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

### -authorization
Use streaming authorization on the TACACS+ server. 
Possible values = ON, OFF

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

### -accounting
Whether the TACACS+ server is currently accepting accounting messages. 
Possible values = ON, OFF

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

### -auditfailedcmds
The state of the TACACS+ server that will receive accounting messages. 
Possible values = ON, OFF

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

### -groupattrname
TACACS+ group attribute name. 
Used for group extraction on the TACACS+ server.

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

### -defaultauthenticationgroup
This is the default group that is chosen when the authentication succeeds in addition to extracted groups.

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

### -attribute1
Name of the custom attribute to be extracted from server and stored at index '1' (where '1' changes for each attribute).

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

### -attribute2
Name of the custom attribute to be extracted from server and stored at index '2' (where '2' changes for each attribute).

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

### -attribute3
Name of the custom attribute to be extracted from server and stored at index '3' (where '3' changes for each attribute).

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

### -attribute4
Name of the custom attribute to be extracted from server and stored at index '4' (where '4' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute5
Name of the custom attribute to be extracted from server and stored at index '5' (where '5' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute6
Name of the custom attribute to be extracted from server and stored at index '6' (where '6' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute7
Name of the custom attribute to be extracted from server and stored at index '7' (where '7' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute8
Name of the custom attribute to be extracted from server and stored at index '8' (where '8' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute9
Name of the custom attribute to be extracted from server and stored at index '9' (where '9' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute10
Name of the custom attribute to be extracted from server and stored at index '10' (where '10' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute11
Name of the custom attribute to be extracted from server and stored at index '11' (where '11' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute12
Name of the custom attribute to be extracted from server and stored at index '12' (where '12' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute13
Name of the custom attribute to be extracted from server and stored at index '13' (where '13' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute14
Name of the custom attribute to be extracted from server and stored at index '14' (where '14' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute15
Name of the custom attribute to be extracted from server and stored at index '15' (where '15' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute16
Name of the custom attribute to be extracted from server and stored at index '16' (where '16' changes for each attribute).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 27
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attributes
List of attribute names separated by ',' which needs to be fetched from tacacs server. 
Note that preceeding and trailing spaces will be removed. 
Attribute name can be 127 bytes and total length of this string should not cross 2047 bytes. 
These attributes have multi-value support separated by ',' and stored as key-value pair in AAA session.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 28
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
File Name : Invoke-ADCUnsetAuthenticationtacacsaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationtacacsaction
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

