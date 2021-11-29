# Invoke-ADCUpdateFeoaction

## SYNOPSIS
Update Front configuration Object.

## SYNTAX

```
Invoke-ADCUpdateFeoaction [-Name] <String> [[-Pageextendcache] <Boolean>] [[-Cachemaxage] <Double>]
 [[-Imgshrinktoattrib] <Boolean>] [[-Imggiftopng] <Boolean>] [[-Imgtowebp] <Boolean>]
 [[-Imgtojpegxr] <Boolean>] [[-Imginline] <Boolean>] [[-Cssimginline] <Boolean>] [[-Jpgoptimize] <Boolean>]
 [[-Imglazyload] <Boolean>] [[-Cssminify] <Boolean>] [[-Cssinline] <Boolean>] [[-Csscombine] <Boolean>]
 [[-Convertimporttolink] <Boolean>] [[-Jsminify] <Boolean>] [[-Jsinline] <Boolean>] [[-Htmlminify] <Boolean>]
 [[-Cssmovetohead] <Boolean>] [[-Jsmovetoend] <Boolean>] [[-Domainsharding] <String>] [[-Dnsshards] <String[]>]
 [[-Clientsidemeasurements] <Boolean>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Front end optimization action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateFeoaction -name <string>
```

An example how to update feoaction configuration Object(s).

## PARAMETERS

### -Name
The name of the front end optimization action.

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

### -Pageextendcache
Extend the time period during which the browser can use the cached resource.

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

### -Cachemaxage
Maxage for cache extension.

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

### -Imgshrinktoattrib
Shrink image dimensions as per the height and width attributes specified in the \<img\> tag.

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

### -Imggiftopng
Convert GIF image formats to PNG formats.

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

### -Imgtowebp
Convert JPEG, GIF, PNG image formats to WEBP format.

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

### -Imgtojpegxr
Convert JPEG, GIF, PNG image formats to JXR format.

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

### -Imginline
Inline images whose size is less than 2KB.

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

### -Cssimginline
Inline small images (less than 2KB) referred within CSS files as background-URLs.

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

### -Jpgoptimize
Remove non-image data such as comments from JPEG images.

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

### -Imglazyload
Download images, only when the user scrolls the page to view them.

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

### -Cssminify
Remove comments and whitespaces from CSSs.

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

### -Cssinline
Inline CSS files, whose size is less than 2KB, within the main page.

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

### -Csscombine
Combine one or more CSS files into one file.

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

### -Convertimporttolink
Convert CSS import statements to HTML link tags.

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

### -Jsminify
Remove comments and whitespaces from JavaScript.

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

### -Jsinline
Convert linked JavaScript files (less than 2KB) to inline JavaScript files.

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

### -Htmlminify
Remove comments and whitespaces from an HTML page.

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

### -Cssmovetohead
Move any CSS file present within the body tag of an HTML page to the head tag.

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

### -Jsmovetoend
Move any JavaScript present in the body tag to the end of the body tag.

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

### -Domainsharding
Domain name of the server.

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

### -Dnsshards
Set of domain names that replaces the parent domain.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clientsidemeasurements
Send AppFlow records about the web pages optimized by this action.
The records provide FEO statistics, such as the number of HTTP requests that have been reduced for this page.
You must enable the Appflow feature before enabling this parameter.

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

### -PassThru
Return details about the created feoaction item.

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
File Name : Invoke-ADCUpdateFeoaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/feo/feoaction/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

