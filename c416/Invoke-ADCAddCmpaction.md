# Invoke-ADCAddCmpaction

## SYNOPSIS
Add Compression configuration Object.

## SYNTAX

```
Invoke-ADCAddCmpaction [-Name] <String> [-Cmptype] <String> [[-Addvaryheader] <String>]
 [[-Varyheadervalue] <String>] [[-Deltatype] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for compression action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddCmpaction -name <string> -cmptype <string>
```

An example how to add cmpaction configuration Object(s).

## PARAMETERS

### -Name
Name of the compression action.
Must begin with an ASCII alphabetic or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Can be changed after the action is added.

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

### -Cmptype
Type of compression performed by this action. 
Available settings function as follows: 
* COMPRESS - Apply GZIP or DEFLATE compression to the response, depending on the request header.
Prefer GZIP. 
* GZIP - Apply GZIP compression. 
* DEFLATE - Apply DEFLATE compression. 
* NOCOMPRESS - Do not compress the response if the request matches a policy that uses this action. 
Possible values = compress, gzip, deflate, nocompress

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

### -Addvaryheader
Control insertion of the Vary header in HTTP responses compressed by Citrix ADC.
Intermediate caches store different versions of the response for different values of the headers present in the Vary response header. 
Possible values = GLOBAL, DISABLED, ENABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: GLOBAL
Accept pipeline input: False
Accept wildcard characters: False
```

### -Varyheadervalue
The value of the HTTP Vary header for compressed responses.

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

### -Deltatype
The type of delta action (if delta type compression action is defined). 
Possible values = PERURL, PERPOLICY

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: PERURL
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created cmpaction item.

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
File Name : Invoke-ADCAddCmpaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cmp/cmpaction/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

