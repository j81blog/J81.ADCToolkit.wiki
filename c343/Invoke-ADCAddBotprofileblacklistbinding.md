# Invoke-ADCAddBotprofileblacklistbinding

## SYNOPSIS
Add Bot configuration Object.

## SYNTAX

```
Invoke-ADCAddBotprofileblacklistbinding [-Name] <String> [[-Bot_blacklist] <Boolean>]
 [[-Bot_blacklist_type] <String>] [[-Bot_blacklist_value] <String>] [[-Bot_blacklist_action] <String[]>]
 [[-Bot_blacklist_enabled] <String>] [[-Logmessage] <String>] [[-Bot_bind_comment] <String>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the blacklist that can be bound to botprofile.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddBotprofileblacklistbinding -name <string>
```

An example how to add botprofile_blacklist_binding configuration Object(s).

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

### -Bot_blacklist
Blacklist binding.
Maximum 32 bindings can be configured per profile for Blacklist detection.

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

### -Bot_blacklist_type
Type of the black-list entry. 
Possible values = IPv4, SUBNET, EXPRESSION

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

### -Bot_blacklist_value
Value of the bot black-list entry.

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

### -Bot_blacklist_action
One or more actions to be taken if bot is detected based on this Blacklist binding.
Only LOG action can be combined with DROP or RESET action. 
Possible values = NONE, LOG, DROP, RESET, REDIRECT

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: NONE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Bot_blacklist_enabled
Enabled or disbaled black-list binding. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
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
Position: 8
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
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created botprofile_blacklist_binding item.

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
File Name : Invoke-ADCAddBotprofileblacklistbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/bot/botprofile_blacklist_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

