---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Expand-ADCResult

## SYNOPSIS
Cleans the result from an ADC function to return only the values

## SYNTAX

```
Expand-ADCResult [[-Result] <Object>] [<CommonParameters>]
```

## DESCRIPTION
Cleans the result from an ADC function to return only the values

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLBvServer | Expand-ADCResult
```

## PARAMETERS

### -Result
Result from a ADC function

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Expand-ADCResult
Version   : v2101.0322
Author    : John Billekens
Requires  : PowerShell v5.1 and up
            ADC 11.x and up

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

