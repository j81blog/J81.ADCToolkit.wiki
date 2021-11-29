# Invoke-ADCExportPolicyurlset

## SYNOPSIS
Export Policy configuration Object.

## SYNTAX

```
Invoke-ADCExportPolicyurlset [-Name] <String> [-Url] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for URL set resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCExportPolicyurlset -name <string> -url <string>
```

An example how to export policyurlset configuration Object(s).

## PARAMETERS

### -Name
Unique name of the url set.
Not case sensitive.
Must begin with an ASCII letter or underscore (_) character and must contain only alphanumeric and underscore characters.
Must not be the name of an existing named expression, pattern set, dataset, string map, or HTTP callout.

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

### -Url
URL (protocol, host, path and file name) from where the CSV (comma separated file) file will be imported or exported.
Each record/line will one entry within the urlset.
The first field contains the URL pattern, subsequent fields contains the metadata, if available.
HTTP, HTTPS and FTP protocols are supported.
NOTE: The operation fails if the destination HTTPS server requires client certificate authentication for access.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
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
File Name : Invoke-ADCExportPolicyurlset
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/policy/policyurlset/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

