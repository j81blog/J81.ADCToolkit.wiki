# Invoke-ADCImportPolicyurlset

## SYNOPSIS
Import Policy configuration Object.

## SYNTAX

```
Invoke-ADCImportPolicyurlset [-Name] <String> [[-Overwrite] <Boolean>] [[-Delimiter] <String>]
 [[-Rowseparator] <String>] [-Url] <String> [[-Interval] <Double>] [[-Privateset] <Boolean>]
 [[-Subdomainexactmatch] <Boolean>] [[-Matchedid] <Double>] [[-Canaryurl] <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for URL set resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCImportPolicyurlset -name <string> -url <string>
```

An example how to import policyurlset configuration Object(s).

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

### -Overwrite
Overwrites the existing file.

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

### -Delimiter
CSV file record delimiter.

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

### -Rowseparator
CSV file row separator.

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
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Interval
The interval, in seconds, rounded down to the nearest 15 minutes, at which the update of urlset occurs.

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

### -Privateset
Prevent this urlset from being exported.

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

### -Subdomainexactmatch
Force exact subdomain matching, ex.
given an entry 'google.com' in the urlset, a request to 'news.google.com' won't match, if subdomainExactMatch is set.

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

### -Matchedid
An ID that would be sent to AppFlow to indicate which URLSet was the last one that matched the requested URL.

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

### -Canaryurl
Add this URL to this urlset.
Used for testing when contents of urlset is kept confidential.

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
File Name : Invoke-ADCImportPolicyurlset
Version   : v2111.2111
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/policy/policyurlset/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

