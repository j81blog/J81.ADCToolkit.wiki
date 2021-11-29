# Invoke-ADCUnsetAppfwlearningsettings

## SYNOPSIS
Unset Application Firewall configuration Object.

## SYNTAX

```
Invoke-ADCUnsetAppfwlearningsettings [[-Profilename] <String>] [[-starturlminthreshold] <Boolean>]
 [[-starturlpercentthreshold] <Boolean>] [[-cookieconsistencyminthreshold] <Boolean>]
 [[-cookieconsistencypercentthreshold] <Boolean>] [[-csrftagminthreshold] <Boolean>]
 [[-csrftagpercentthreshold] <Boolean>] [[-fieldconsistencyminthreshold] <Boolean>]
 [[-fieldconsistencypercentthreshold] <Boolean>] [[-crosssitescriptingminthreshold] <Boolean>]
 [[-crosssitescriptingpercentthreshold] <Boolean>] [[-sqlinjectionminthreshold] <Boolean>]
 [[-sqlinjectionpercentthreshold] <Boolean>] [[-fieldformatminthreshold] <Boolean>]
 [[-fieldformatpercentthreshold] <Boolean>] [[-creditcardnumberminthreshold] <Boolean>]
 [[-creditcardnumberpercentthreshold] <Boolean>] [[-contenttypeminthreshold] <Boolean>]
 [[-contenttypepercentthreshold] <Boolean>] [[-xmlwsiminthreshold] <Boolean>]
 [[-xmlwsipercentthreshold] <Boolean>] [[-xmlattachmentminthreshold] <Boolean>]
 [[-xmlattachmentpercentthreshold] <Boolean>] [[-fieldformatautodeploygraceperiod] <Boolean>]
 [[-sqlinjectionautodeploygraceperiod] <Boolean>] [[-crosssitescriptingautodeploygraceperiod] <Boolean>]
 [[-starturlautodeploygraceperiod] <Boolean>] [[-cookieconsistencyautodeploygraceperiod] <Boolean>]
 [[-csrftagautodeploygraceperiod] <Boolean>] [[-fieldconsistencyautodeploygraceperiod] <Boolean>]
 [[-contenttypeautodeploygraceperiod] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for learning settings resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetAppfwlearningsettings -profilename <string>
```

An example how to unset appfwlearningsettings configuration Object(s).

## PARAMETERS

### -Profilename
Name of the profile.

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

### -starturlminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn start URLs.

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

### -starturlpercentthreshold
Minimum percentage of application firewall sessions that must contain a particular start URL pattern for the learning engine to learn that start URL.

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

### -cookieconsistencyminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn cookies.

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

### -cookieconsistencypercentthreshold
Minimum percentage of application firewall sessions that must contain a particular cookie pattern for the learning engine to learn that cookie.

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

### -csrftagminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn cross-site request forgery (CSRF) tags.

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

### -csrftagpercentthreshold
Minimum percentage of application firewall sessions that must contain a particular CSRF tag for the learning engine to learn that CSRF tag.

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

### -fieldconsistencyminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn field consistency information.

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

### -fieldconsistencypercentthreshold
Minimum percentage of application firewall sessions that must contain a particular field consistency pattern for the learning engine to learn that field consistency pattern.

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

### -crosssitescriptingminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn HTML cross-site scripting patterns.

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

### -crosssitescriptingpercentthreshold
Minimum percentage of application firewall sessions that must contain a particular cross-site scripting pattern for the learning engine to learn that cross-site scripting pattern.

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

### -sqlinjectionminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn HTML SQL injection patterns.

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

### -sqlinjectionpercentthreshold
Minimum percentage of application firewall sessions that must contain a particular HTML SQL injection pattern for the learning engine to learn that HTML SQL injection pattern.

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

### -fieldformatminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn field formats.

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

### -fieldformatpercentthreshold
Minimum percentage of application firewall sessions that must contain a particular web form field pattern for the learning engine to recommend a field format for that form field.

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

### -creditcardnumberminthreshold
Minimum threshold to learn Credit Card information.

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

### -creditcardnumberpercentthreshold
Minimum threshold in percent to learn Credit Card information.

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

### -contenttypeminthreshold
Minimum threshold to learn Content Type information.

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

### -contenttypepercentthreshold
Minimum threshold in percent to learn Content Type information.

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

### -xmlwsiminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn web services interoperability (WSI) information.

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

### -xmlwsipercentthreshold
Minimum percentage of application firewall sessions that must contain a particular pattern for the learning engine to learn a web services interoperability (WSI) pattern.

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

### -xmlattachmentminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn XML attachment patterns.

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

### -xmlattachmentpercentthreshold
Minimum percentage of application firewall sessions that must contain a particular XML attachment pattern for the learning engine to learn that XML attachment pattern.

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

### -fieldformatautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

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

### -sqlinjectionautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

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

### -crosssitescriptingautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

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

### -starturlautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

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

### -cookieconsistencyautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 29
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -csrftagautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 30
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -fieldconsistencyautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -contenttypeautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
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
File Name : Invoke-ADCUnsetAppfwlearningsettings
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appfw/appfwlearningsettings
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

