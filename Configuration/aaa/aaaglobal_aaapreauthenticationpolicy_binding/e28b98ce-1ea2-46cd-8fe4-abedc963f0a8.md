---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCGetAaaglobalaaapreauthenticationpolicybinding

## SYNOPSIS
Get AAA configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAaaglobalaaapreauthenticationpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetAaaglobalaaapreauthenticationpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the aaapreauthenticationpolicy that can be bound to aaaglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAaaglobalaaapreauthenticationpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAaaglobalaaapreauthenticationpolicybinding -GetAll
```

Get all aaaglobal_aaapreauthenticationpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAaaglobalaaapreauthenticationpolicybinding -Count
```

Get the number of aaaglobal_aaapreauthenticationpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetAaaglobalaaapreauthenticationpolicybinding -name <string>
```

Get aaaglobal_aaapreauthenticationpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetAaaglobalaaapreauthenticationpolicybinding -Filter @{ 'name'='<value>' }
```

Get aaaglobal_aaapreauthenticationpolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the aaaglobal_aaapreauthenticationpolicy_binding object(s) will be returned.

```yaml
Type: SwitchParameter
Parameter Sets: Count
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Filter
Specify a filter.
-Filter @{ 'name'='\<value\>' }

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: @{ }
Accept pipeline input: False
Accept wildcard characters: False
```

### -GetAll
Retrieve all aaaglobal_aaapreauthenticationpolicy_binding object(s).

```yaml
Type: SwitchParameter
Parameter Sets: GetAll
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCGetAaaglobalaaapreauthenticationpolicybinding
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/aaa/aaaglobal_aaapreauthenticationpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

