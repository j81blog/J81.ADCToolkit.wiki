# Invoke-ADCAddBotprofileipreputationbinding

## SYNOPSIS
Add Bot configuration Object.

## SYNTAX

```
Invoke-ADCAddBotprofileipreputationbinding [-Name] <String> [[-Bot_ipreputation] <Boolean>]
 [[-Category] <String>] [[-Bot_iprep_enabled] <String>] [[-Bot_iprep_action] <String[]>]
 [[-Logmessage] <String>] [[-Bot_bind_comment] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the ipreputation that can be bound to botprofile.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddBotprofileipreputationbinding -name <string>
```

An example how to add botprofile_ipreputation_binding configuration Object(s).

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

### -Bot_ipreputation
IP reputation binding.
For each category, only one binding is allowed.
To update the values of an existing binding, user has to first unbind that binding, and then needs to bind again with the new values.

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

### -Category
IP Repuation category.
Following IP Reuputation categories are allowed: *IP_BASED - This category checks whether client IP is malicious or not.
*BOTNET - This category includes Botnet C;C channels, and infected zombie machines controlled by Bot master.
*SPAM_SOURCES - This category includes tunneling spam messages through a proxy, anomalous SMTP activities, and forum spam activities.
*SCANNERS - This category includes all reconnaissance such as probes, host scan, domain scan, and password brute force attack.
*DOS - This category includes DOS, DDOS, anomalous sync flood, and anomalous traffic detection.
*REPUTATION - This category denies access from IP addresses currently known to be infected with malware.
This category also includes IPs with average low Webroot Reputation Index score.
Enabling this category will prevent access from sources identified to contact malware distribution points.
*PHISHING - This category includes IP addresses hosting phishing sites and other kinds of fraud activities such as ad click fraud or gaming fraud.
*PROXY - This category includes IP addresses providing proxy services.
*NETWORK - IPs providing proxy and anonymization services including The Onion Router aka TOR or darknet.
*MOBILE_THREATS - This category checks client IP with the list of IPs harmful for mobile devices. 
Possible values = IP, BOTNETS, SPAM_SOURCES, SCANNERS, DOS, REPUTATION, PHISHING, PROXY, NETWORK, MOBILE_THREATS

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

### -Bot_iprep_enabled
Enabled or disabled IP-repuation binding. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Bot_iprep_action
One or more actions to be taken if bot is detected based on this IP Reputation binding.
Only LOG action can be combinded with DROP, RESET, REDIRECT or MITIGATION action. 
Possible values = NONE, LOG, DROP, REDIRECT, RESET, MITIGATION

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

### -Logmessage
Message to be logged for this binding.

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

### -Bot_bind_comment
Any comments about this binding.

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

### -PassThru
Return details about the created botprofile_ipreputation_binding item.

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
File Name : Invoke-ADCAddBotprofileipreputationbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/bot/botprofile_ipreputation_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

