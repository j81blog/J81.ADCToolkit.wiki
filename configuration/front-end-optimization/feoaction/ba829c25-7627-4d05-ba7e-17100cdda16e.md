# Invoke-ADCUnsetFeoaction

## SYNOPSIS
Unset Front configuration Object.

## SYNTAX

```
Invoke-ADCUnsetFeoaction [[-Name] <String>] [[-pageextendcache] <Boolean>] [[-imgshrinktoattrib] <Boolean>]
 [[-imggiftopng] <Boolean>] [[-imgtowebp] <Boolean>] [[-imgtojpegxr] <Boolean>] [[-imginline] <Boolean>]
 [[-cssimginline] <Boolean>] [[-jpgoptimize] <Boolean>] [[-imglazyload] <Boolean>] [[-cssminify] <Boolean>]
 [[-cssinline] <Boolean>] [[-csscombine] <Boolean>] [[-convertimporttolink] <Boolean>] [[-jsminify] <Boolean>]
 [[-jsinline] <Boolean>] [[-htmlminify] <Boolean>] [[-cssmovetohead] <Boolean>] [[-jsmovetoend] <Boolean>]
 [[-clientsidemeasurements] <Boolean>] [[-domainsharding] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Front end optimization action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetFeoaction -name <string>
```

An example how to unset feoaction configuration Object(s).

## PARAMETERS

### -Name
The name of the front end optimization action.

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

### -pageextendcache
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

### -imgshrinktoattrib
Shrink image dimensions as per the height and width attributes specified in the \<img\> tag.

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

### -imggiftopng
Convert GIF image formats to PNG formats.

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

### -imgtowebp
Convert JPEG, GIF, PNG image formats to WEBP format.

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

### -imgtojpegxr
Convert JPEG, GIF, PNG image formats to JXR format.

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

### -imginline
Inline images whose size is less than 2KB.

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

### -cssimginline
Inline small images (less than 2KB) referred within CSS files as background-URLs.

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

### -jpgoptimize
Remove non-image data such as comments from JPEG images.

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

### -imglazyload
Download images, only when the user scrolls the page to view them.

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

### -cssminify
Remove comments and whitespaces from CSSs.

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

### -cssinline
Inline CSS files, whose size is less than 2KB, within the main page.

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

### -csscombine
Combine one or more CSS files into one file.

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

### -convertimporttolink
Convert CSS import statements to HTML link tags.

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

### -jsminify
Remove comments and whitespaces from JavaScript.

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

### -jsinline
Convert linked JavaScript files (less than 2KB) to inline JavaScript files.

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

### -htmlminify
Remove comments and whitespaces from an HTML page.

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

### -cssmovetohead
Move any CSS file present within the body tag of an HTML page to the head tag.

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

### -jsmovetoend
Move any JavaScript present in the body tag to the end of the body tag.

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

### -clientsidemeasurements
Send AppFlow records about the web pages optimized by this action.
The records provide FEO statistics, such as the number of HTTP requests that have been reduced for this page.
You must enable the Appflow feature before enabling this parameter.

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

### -domainsharding
Domain name of the server.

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
File Name : Invoke-ADCUnsetFeoaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/feo/feoaction
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

