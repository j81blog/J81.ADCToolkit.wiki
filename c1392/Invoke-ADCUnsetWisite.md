# Invoke-ADCUnsetWisite

## SYNOPSIS
Unset WebInterface configuration Object.

## SYNTAX

```
Invoke-ADCUnsetWisite [[-Sitepath] <String>] [[-appwelcomemessage] <Boolean>] [[-welcomemessage] <Boolean>]
 [[-footertext] <Boolean>] [[-loginsysmessage] <Boolean>] [[-preloginbutton] <Boolean>]
 [[-preloginmessage] <Boolean>] [[-prelogintitle] <Boolean>] [[-userinterfacebranding] <Boolean>]
 [[-logindomains] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for WI site resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetWisite -sitepath <string>
```

An example how to unset wisite configuration Object(s).

## PARAMETERS

### -Sitepath
Path to the Web Interface site being created on the Citrix ADC.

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

### -appwelcomemessage
Specifies localized text to appear at the top of the main content area of the Applications screen.
LanguageCode is en, de, es, fr, ja, or any other supported language identifier.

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

### -welcomemessage
Localized welcome message that appears on the welcome area of the login screen.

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

### -footertext
Localized text that appears in the footer area of all pages.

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

### -loginsysmessage
Localized text that appears at the bottom of the main content area of the login screen.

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

### -preloginbutton
Localized text that appears as the name of the pre-login message confirmation button.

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

### -preloginmessage
Localized text that appears on the pre-login message page.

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

### -prelogintitle
Localized text that appears as the title of the pre-login message page.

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

### -userinterfacebranding
Specifies whether the site is focused towards users accessing applications or desktops.
Setting the parameter to Desktops changes the functionality of the site to improve the experience for XenDesktop users.
Citrix recommends using this setting for any deployment that includes XenDesktop. 
Possible values = Desktops, Applications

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

### -logindomains
\[List of NetBIOS domain names\], Domain names to use for access restriction. 
Only takes effect when used in conjunction with the RestrictDomains setting.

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
File Name : Invoke-ADCUnsetWisite
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/wi/wisite
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

