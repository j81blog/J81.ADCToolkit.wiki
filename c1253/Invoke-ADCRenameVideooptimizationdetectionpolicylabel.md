# Invoke-ADCRenameVideooptimizationdetectionpolicylabel

## SYNOPSIS
Rename VideoOptimization configuration Object.

## SYNTAX

```
Invoke-ADCRenameVideooptimizationdetectionpolicylabel [-Labelname] <String> [-Newname] <String> [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for videooptimization detection policy label resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCRenameVideooptimizationdetectionpolicylabel -labelname <string> -newname <string>
```

An example how to rename videooptimizationdetectionpolicylabel configuration Object(s).

## PARAMETERS

### -Labelname
Name for the Video optimization detection policy label.
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period ( 
.) hash (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after the videooptimization detection policy label is added.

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

### -Newname
New name for the videooptimization detection policy label.
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen ( 
-), period (.) hash (#), space ( ), at (@), equals (=), colon (:), and underscore characters.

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

### -PassThru
Return details about the created videooptimizationdetectionpolicylabel item.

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
File Name : Invoke-ADCRenameVideooptimizationdetectionpolicylabel
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/videooptimization/videooptimizationdetectionpolicylabel/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

