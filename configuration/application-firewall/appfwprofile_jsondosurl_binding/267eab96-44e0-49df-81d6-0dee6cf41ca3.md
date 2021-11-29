# Invoke-ADCDeleteAppfwprofilejsondosurlbinding

## SYNOPSIS
Delete Application Firewall configuration Object.

## SYNTAX

```
Invoke-ADCDeleteAppfwprofilejsondosurlbinding [-Name] <String> [[-Jsondosurl] <String>] [[-Ruletype] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the jsondosurl that can be bound to appfwprofile.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCDeleteAppfwprofilejsondosurlbinding -Name <string>
```

An example how to delete appfwprofile_jsondosurl_binding configuration Object(s).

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

### -Jsondosurl
The URL on which we need to enforce the specified JSON denial-of-service (JSONDoS) attack protections.
An JSON DoS configuration consists of the following items: * URL.
PCRE-format regular expression for the URL.
* Maximum-document-length-check toggle.
ON to enable this check, OFF to disable it.
* Maximum document length.
Positive integer representing the maximum length of the JSON document.
* Maximum-container-depth-check toggle.
ON to enable, OFF to disable.
* Maximum container depth.
Positive integer representing the maximum container depth of the JSON document.
* Maximum-object-key-count-check toggle.
ON to enable, OFF to disable.
* Maximum object key count.
Positive integer representing the maximum allowed number of keys in any of the JSON object.
* Maximum-object-key-length-check toggle.
ON to enable, OFF to disable.
* Maximum object key length.
Positive integer representing the maximum allowed length of key in any of the JSON object.
* Maximum-array-value-count-check toggle.
ON to enable, OFF to disable.
* Maximum array value count.
Positive integer representing the maximum allowed number of values in any of the JSON array.
* Maximum-string-length-check toggle.
ON to enable, OFF to disable.
* Maximum string length.
Positive integer representing the maximum length of string in JSON.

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

### -Ruletype
Specifies rule type of binding. 
Possible values = ALLOW, DENY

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
File Name : Invoke-ADCDeleteAppfwprofilejsondosurlbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appfw/appfwprofile_jsondosurl_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

