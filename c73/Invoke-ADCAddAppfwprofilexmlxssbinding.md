# Invoke-ADCAddAppfwprofilexmlxssbinding

## SYNOPSIS
Add Application Firewall configuration Object.

## SYNTAX

```
Invoke-ADCAddAppfwprofilexmlxssbinding [-Name] <String> [[-Comment] <String>] [[-State] <String>]
 [[-Xmlxss] <String>] [[-Isregex_xmlxss] <String>] [[-As_scan_location_xmlxss] <String>]
 [[-Isautodeployed] <String>] [[-Resourceid] <String>] [[-Ruletype] <String>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the xmlxss that can be bound to appfwprofile.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddAppfwprofilexmlxssbinding -name <string>
```

An example how to add appfwprofile_xmlxss_binding configuration Object(s).

## PARAMETERS

### -Name
Name of the profile to which to bind an exemption or rule.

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

### -Comment
Any comments about the purpose of profile, or other useful information about the profile.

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

### -State
Enabled. 
Possible values = ENABLED, DISABLED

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

### -Xmlxss
Exempt the specified URL from the XML cross-site scripting (XSS) check.
An XML cross-site scripting exemption (relaxation) consists of the following items: * URL.
URL to exempt, as a string or a PCRE-format regular expression.
* ISREGEX flag.
REGEX if URL is a regular expression, NOTREGEX if URL is a fixed string.
* Location.
ELEMENT if the attachment is located in an XML element, ATTRIBUTE if located in an XML attribute.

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

### -Isregex_xmlxss
Is the XML XSS exempted field name a regular expression?. 
Possible values = REGEX, NOTREGEX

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

### -As_scan_location_xmlxss
Location of XSS injection exception - XML Element or Attribute. 
Possible values = ELEMENT, ATTRIBUTE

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

### -Isautodeployed
Is the rule auto deployed by dynamic profile ?. 
Possible values = AUTODEPLOYED, NOTAUTODEPLOYED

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

### -Resourceid
A "id" that identifies the rule.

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

### -Ruletype
Specifies rule type of binding. 
Possible values = ALLOW, DENY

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

### -PassThru
Return details about the created appfwprofile_xmlxss_binding item.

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
File Name : Invoke-ADCAddAppfwprofilexmlxssbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appfw/appfwprofile_xmlxss_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

