# Invoke-ADCDeleteAppfwlearningdata

## SYNOPSIS
Delete Application Firewall configuration Object.

## SYNTAX

```
Invoke-ADCDeleteAppfwlearningdata [[-Profilename] <String>] [[-Starturl] <String>]
 [[-Cookieconsistency] <String>] [[-Fieldconsistency] <String>] [[-Formactionurl_ffc] <String>]
 [[-Contenttype] <String>] [[-Crosssitescripting] <String>] [[-Formactionurl_xss] <String>]
 [[-As_scan_location_xss] <String>] [[-As_value_type_xss] <String>] [[-As_value_expr_xss] <String>]
 [[-Sqlinjection] <String>] [[-Formactionurl_sql] <String>] [[-As_scan_location_sql] <String>]
 [[-As_value_type_sql] <String>] [[-As_value_expr_sql] <String>] [[-Fieldformat] <String>]
 [[-Formactionurl_ff] <String>] [[-Csrftag] <String>] [[-Csrfformoriginurl] <String>]
 [[-Creditcardnumber] <String>] [[-Creditcardnumberurl] <String>] [[-Xmldoscheck] <String>]
 [[-Xmlwsicheck] <String>] [[-Xmlattachmentcheck] <String>] [[-Totalxmlrequests] <Boolean>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for learning data resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCDeleteAppfwlearningdata
```

An example how to delete appfwlearningdata configuration Object(s).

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

### -Starturl
Start URL configuration.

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

### -Cookieconsistency
Cookie Name.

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

### -Fieldconsistency
Form field name.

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

### -Formactionurl_ffc
Form action URL.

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

### -Contenttype
Content Type Name.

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

### -Crosssitescripting
Cross-site scripting.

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

### -Formactionurl_xss
Form action URL.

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

### -As_scan_location_xss
Location of cross-site scripting exception - form field, header, cookie or url. 
Possible values = FORMFIELD, HEADER, COOKIE, URL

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

### -As_value_type_xss
XSS value type.
(Tag | Attribute | Pattern). 
Possible values = Tag, Attribute, Pattern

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

### -As_value_expr_xss
XSS value expressions consistituting expressions for Tag, Attribute or Pattern.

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

### -Sqlinjection
Form field name.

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

### -Formactionurl_sql
Form action URL.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -As_scan_location_sql
Location of sql injection exception - form field, header or cookie. 
Possible values = FORMFIELD, HEADER, COOKIE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -As_value_type_sql
SQL value type.
Keyword, SpecialString or Wildchar. 
Possible values = Keyword, SpecialString, Wildchar

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -As_value_expr_sql
SQL value expressions consistituting expressions for Keyword, SpecialString or Wildchar.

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

### -Fieldformat
Field format name.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Formactionurl_ff
Form action URL.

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

### -Csrftag
CSRF Form Action URL.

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

### -Csrfformoriginurl
CSRF Form Origin URL.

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

### -Creditcardnumber
The object expression that is to be excluded from safe commerce check.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Creditcardnumberurl
The url for which the list of credit card numbers are needed to be bypassed from inspection.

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

### -Xmldoscheck
XML Denial of Service check, one of 
MaxAttributes 
MaxAttributeNameLength 
MaxAttributeValueLength 
MaxElementNameLength 
MaxFileSize 
MinFileSize 
MaxCDATALength 
MaxElements 
MaxElementDepth 
MaxElementChildren 
NumDTDs 
NumProcessingInstructions 
NumExternalEntities 
MaxEntityExpansions 
MaxEntityExpansionDepth 
MaxNamespaces 
MaxNamespaceUriLength 
MaxSOAPArraySize 
MaxSOAPArrayRank 
.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Xmlwsicheck
Web Services Interoperability Rule ID.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Xmlattachmentcheck
XML Attachment Content-Type.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Totalxmlrequests
Total XML requests.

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
File Name : Invoke-ADCDeleteAppfwlearningdata
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appfw/appfwlearningdata/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

