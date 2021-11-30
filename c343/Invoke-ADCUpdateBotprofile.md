# Invoke-ADCUpdateBotprofile

## SYNOPSIS
Update Bot configuration Object.

## SYNTAX

```
Invoke-ADCUpdateBotprofile [-Name] <String> [[-Signature] <String>] [[-Errorurl] <String>]
 [[-Trapurl] <String>] [[-Comment] <String>] [[-Bot_enable_white_list] <String>]
 [[-Bot_enable_black_list] <String>] [[-Bot_enable_rate_limit] <String>] [[-Devicefingerprint] <String>]
 [[-Devicefingerprintaction] <String[]>] [[-Bot_enable_ip_reputation] <String>] [[-Trap] <String>]
 [[-Signaturenouseragentheaderaction] <String[]>] [[-Signaturemultipleuseragentheaderaction] <String[]>]
 [[-Trapaction] <String[]>] [[-Bot_enable_tps] <String>] [[-Devicefingerprintmobile] <String[]>]
 [[-Clientipexpression] <String>] [[-Kmjavascriptname] <String>] [[-Kmdetection] <String>]
 [[-Kmeventspostbodylimit] <Double>] [[-Verboseloglevel] <String>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for Bot profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateBotprofile -name <string>
```

An example how to update botprofile configuration Object(s).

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

### -Signature
Name of object containing bot static signature details.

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

### -Errorurl
URL that Bot protection uses as the Error URL.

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

### -Trapurl
URL that Bot protection uses as the Trap URL.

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

### -Comment
Any comments about the purpose of profile, or other useful information about the profile.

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

### -Bot_enable_white_list
Enable white-list bot detection. 
Possible values = ON, OFF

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

### -Bot_enable_black_list
Enable black-list bot detection. 
Possible values = ON, OFF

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

### -Bot_enable_rate_limit
Enable rate-limit bot detection. 
Possible values = ON, OFF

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

### -Devicefingerprint
Enable device-fingerprint bot detection. 
Possible values = ON, OFF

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

### -Devicefingerprintaction
Action to be taken for device-fingerprint based bot detection. 
Possible values = NONE, LOG, DROP, REDIRECT, RESET, MITIGATION

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Bot_enable_ip_reputation
Enable IP-reputation bot detection. 
Possible values = ON, OFF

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

### -Trap
Enable trap bot detection. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Signaturenouseragentheaderaction
Actions to be taken if no User-Agent header in the request (Applicable if Signature check is enabled). 
Possible values = NONE, LOG, DROP, REDIRECT, RESET

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Signaturemultipleuseragentheaderaction
Actions to be taken if multiple User-Agent headers are seen in a request (Applicable if Signature check is enabled).
Log action should be combined with other actions. 
Possible values = CHECKLAST, LOG, DROP, REDIRECT, RESET

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Trapaction
Action to be taken for bot trap based bot detection. 
Possible values = NONE, LOG, DROP, REDIRECT, RESET

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Bot_enable_tps
Enable TPS. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Devicefingerprintmobile
Enabling bot device fingerprint protection for mobile clients. 
Possible values = NONE, Android, iOS

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clientipexpression
Expression to get the client IP.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Kmjavascriptname
Name of the JavaScript file that the Bot Management feature will insert in the response for keyboard-mouse based detection. 
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.) hash (#), space ( ), at (@), equals (=), colon (:), and underscore characters.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Kmdetection
Enable keyboard-mouse based bot detection. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Kmeventspostbodylimit
Size of the KM data send by the browser, needs to be processed on ADC.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Verboseloglevel
Bot verbose Logging.
Based on the log level, ADC will log additional information whenever client is detected as a bot. 
Possible values = NONE, HTTP_FULL_HEADER

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created botprofile item.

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
File Name : Invoke-ADCUpdateBotprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/bot/botprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

