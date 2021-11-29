# Invoke-ADCAddBotprofileratelimitbinding

## SYNOPSIS
Add Bot configuration Object.

## SYNTAX

```
Invoke-ADCAddBotprofileratelimitbinding [-Name] <String> [[-Bot_ratelimit] <Boolean>]
 [[-Bot_rate_limit_type] <String>] [[-Bot_rate_limit_url] <String>] [[-Cookiename] <String>] [[-Rate] <Double>]
 [[-Timeslice] <Double>] [[-Bot_rate_limit_action] <String[]>] [[-Bot_rate_limit_enabled] <String>]
 [[-Logmessage] <String>] [[-Bot_bind_comment] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the ratelimit that can be bound to botprofile.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddBotprofileratelimitbinding -name <string>
```

An example how to add botprofile_ratelimit_binding configuration Object(s).

## PARAMETERS

### -Name
Name for the profile.
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.), pound (#), space ( ), at (@), equals (=), colon (:), and underscore (_) characters.
Cannot be changed after the profile is added.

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

### -Bot_ratelimit
Rate-limit binding.
Maximum 30 bindings can be configured per profile for rate-limit detection.
For SOURCE_IP type, only one binding can be configured, and for URL type, only one binding is allowed per URL, and for SESSION type, only one binding is allowed for a cookie name.
To update the values of an existing binding, user has to first unbind that binding, and then needs to bind again with new values.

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

### -Bot_rate_limit_type
Rate-limiting type Following rate-limiting types are allowed: *SOURCE_IP - Rate-limiting based on the client IP.
*SESSION - Rate-limiting based on the configured cookie name.
*URL - Rate-limiting based on the configured URL. 
Possible values = SESSION, SOURCE_IP, URL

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

### -Bot_rate_limit_url
URL for the resource based rate-limiting.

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

### -Cookiename
Cookie name which is used to identify the session for session rate-limiting.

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

### -Rate
Maximum number of requests that are allowed in this session in the given period time.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 1
Accept pipeline input: False
Accept wildcard characters: False
```

### -Timeslice
Time interval during which requests are tracked to check if they cross the given rate.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 1000
Accept pipeline input: False
Accept wildcard characters: False
```

### -Bot_rate_limit_action
One or more actions to be taken when the current rate becomes more than the configured rate.
Only LOG action can be combined with DROP, REDIRECT or RESET action. 
Possible values = NONE, LOG, DROP, REDIRECT, RESET

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: NONE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Bot_rate_limit_enabled
Enable or disable rate-limit binding. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Logmessage
Message to be logged for this binding.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Bot_bind_comment
Any comments about this binding.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created botprofile_ratelimit_binding item.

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
File Name : Invoke-ADCAddBotprofileratelimitbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/bot/botprofile_ratelimit_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

