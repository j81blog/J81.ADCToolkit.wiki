# Invoke-ADCUpdateAppfwlearningsettings

## SYNOPSIS
Update Application Firewall configuration Object.

## SYNTAX

```
Invoke-ADCUpdateAppfwlearningsettings [-Profilename] <String> [[-Starturlminthreshold] <Double>]
 [[-Starturlpercentthreshold] <Double>] [[-Cookieconsistencyminthreshold] <Double>]
 [[-Cookieconsistencypercentthreshold] <Double>] [[-Csrftagminthreshold] <Double>]
 [[-Csrftagpercentthreshold] <Double>] [[-Fieldconsistencyminthreshold] <Double>]
 [[-Fieldconsistencypercentthreshold] <Double>] [[-Crosssitescriptingminthreshold] <Double>]
 [[-Crosssitescriptingpercentthreshold] <Double>] [[-Sqlinjectionminthreshold] <Double>]
 [[-Sqlinjectionpercentthreshold] <Double>] [[-Fieldformatminthreshold] <Double>]
 [[-Fieldformatpercentthreshold] <Double>] [[-Creditcardnumberminthreshold] <Double>]
 [[-Creditcardnumberpercentthreshold] <Double>] [[-Contenttypeminthreshold] <Double>]
 [[-Contenttypepercentthreshold] <Double>] [[-Xmlwsiminthreshold] <Double>]
 [[-Xmlwsipercentthreshold] <Double>] [[-Xmlattachmentminthreshold] <Double>]
 [[-Xmlattachmentpercentthreshold] <Double>] [[-Fieldformatautodeploygraceperiod] <Double>]
 [[-Sqlinjectionautodeploygraceperiod] <Double>] [[-Crosssitescriptingautodeploygraceperiod] <Double>]
 [[-Starturlautodeploygraceperiod] <Double>] [[-Cookieconsistencyautodeploygraceperiod] <Double>]
 [[-Csrftagautodeploygraceperiod] <Double>] [[-Fieldconsistencyautodeploygraceperiod] <Double>]
 [[-Contenttypeautodeploygraceperiod] <Double>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for learning settings resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateAppfwlearningsettings -profilename <string>
```

An example how to update appfwlearningsettings configuration Object(s).

## PARAMETERS

### -Profilename
Name of the profile.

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

### -Starturlminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn start URLs.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Starturlpercentthreshold
Minimum percentage of application firewall sessions that must contain a particular start URL pattern for the learning engine to learn that start URL.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cookieconsistencyminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn cookies.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cookieconsistencypercentthreshold
Minimum percentage of application firewall sessions that must contain a particular cookie pattern for the learning engine to learn that cookie.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Csrftagminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn cross-site request forgery (CSRF) tags.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Csrftagpercentthreshold
Minimum percentage of application firewall sessions that must contain a particular CSRF tag for the learning engine to learn that CSRF tag.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Fieldconsistencyminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn field consistency information.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Fieldconsistencypercentthreshold
Minimum percentage of application firewall sessions that must contain a particular field consistency pattern for the learning engine to learn that field consistency pattern.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Crosssitescriptingminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn HTML cross-site scripting patterns.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Crosssitescriptingpercentthreshold
Minimum percentage of application firewall sessions that must contain a particular cross-site scripting pattern for the learning engine to learn that cross-site scripting pattern.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sqlinjectionminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn HTML SQL injection patterns.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sqlinjectionpercentthreshold
Minimum percentage of application firewall sessions that must contain a particular HTML SQL injection pattern for the learning engine to learn that HTML SQL injection pattern.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Fieldformatminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn field formats.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Fieldformatpercentthreshold
Minimum percentage of application firewall sessions that must contain a particular web form field pattern for the learning engine to recommend a field format for that form field.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Creditcardnumberminthreshold
Minimum threshold to learn Credit Card information.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Creditcardnumberpercentthreshold
Minimum threshold in percent to learn Credit Card information.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Contenttypeminthreshold
Minimum threshold to learn Content Type information.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Contenttypepercentthreshold
Minimum threshold in percent to learn Content Type information.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Xmlwsiminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn web services interoperability (WSI) information.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Xmlwsipercentthreshold
Minimum percentage of application firewall sessions that must contain a particular pattern for the learning engine to learn a web services interoperability (WSI) pattern.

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

### -Xmlattachmentminthreshold
Minimum number of application firewall sessions that the learning engine must observe to learn XML attachment patterns.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Xmlattachmentpercentthreshold
Minimum percentage of application firewall sessions that must contain a particular XML attachment pattern for the learning engine to learn that XML attachment pattern.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Fieldformatautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sqlinjectionautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Crosssitescriptingautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 27
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Starturlautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 28
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cookieconsistencyautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 29
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Csrftagautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 30
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Fieldconsistencyautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Contenttypeautodeploygraceperiod
The number of minutes after the threshold hit alert the learned rule will be deployed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created appfwlearningsettings item.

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
File Name : Invoke-ADCUpdateAppfwlearningsettings
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appfw/appfwlearningsettings/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

