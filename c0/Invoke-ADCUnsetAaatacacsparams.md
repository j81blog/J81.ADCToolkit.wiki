# Invoke-ADCUnsetAaatacacsparams

## SYNOPSIS
Unset AAA configuration Object.

## SYNTAX

```
Invoke-ADCUnsetAaatacacsparams [[-serverip] <Boolean>] [[-serverport] <Boolean>] [[-authtimeout] <Boolean>]
 [[-tacacssecret] <Boolean>] [[-authorization] <Boolean>] [[-accounting] <Boolean>]
 [[-auditfailedcmds] <Boolean>] [[-groupattrname] <Boolean>] [[-defaultauthenticationgroup] <Boolean>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for tacacs parameters resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetAaatacacsparams
```

An example how to unset aaatacacsparams configuration Object(s).

## PARAMETERS

### -serverip
IP address of your TACACS+ server.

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

### -serverport
Port number on which the TACACS+ server listens for connections.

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

### -authtimeout
Maximum number of seconds that the Citrix ADC waits for a response from the TACACS+ server.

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

### -tacacssecret
Key shared between the TACACS+ server and clients.
Required for allowing the Citrix ADC to communicate with the TACACS+ server.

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

### -authorization
Use streaming authorization on the TACACS+ server. 
Possible values = ON, OFF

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

### -accounting
Send accounting messages to the TACACS+ server. 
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

### -auditfailedcmds
The option for sending accounting messages to the TACACS+ server. 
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

### -groupattrname
TACACS+ group attribute name.Used for group extraction on the TACACS+ server.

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

### -defaultauthenticationgroup
This is the default group that is chosen when the authentication succeeds in addition to extracted groups.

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
File Name : Invoke-ADCUnsetAaatacacsparams
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/aaa/aaatacacsparams
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

