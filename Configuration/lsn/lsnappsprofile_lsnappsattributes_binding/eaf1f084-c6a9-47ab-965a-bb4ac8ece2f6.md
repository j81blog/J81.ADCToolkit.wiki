---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCGetLsnappsprofilelsnappsattributesbinding

## SYNOPSIS
Get Lsn configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLsnappsprofilelsnappsattributesbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLsnappsprofilelsnappsattributesbinding [-Appsprofilename <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetLsnappsprofilelsnappsattributesbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the lsnappsattributes that can be bound to lsnappsprofile.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLsnappsprofilelsnappsattributesbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLsnappsprofilelsnappsattributesbinding -GetAll
```

Get all lsnappsprofile_lsnappsattributes_binding data.

### EXAMPLE 3
```
Invoke-ADCGetLsnappsprofilelsnappsattributesbinding -Count
```

Get the number of lsnappsprofile_lsnappsattributes_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetLsnappsprofilelsnappsattributesbinding -name <string>
```

Get lsnappsprofile_lsnappsattributes_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetLsnappsprofilelsnappsattributesbinding -Filter @{ 'name'='<value>' }
```

Get lsnappsprofile_lsnappsattributes_binding data with a filter.

## PARAMETERS

### -Appsprofilename
Name for the LSN application profile.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the LSN application profile is created.

```yaml
Type: String
Parameter Sets: GetByResource
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Count
If specified, the count of the lsnappsprofile_lsnappsattributes_binding object(s) will be returned.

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
Retrieve all lsnappsprofile_lsnappsattributes_binding object(s).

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
File Name : Invoke-ADCGetLsnappsprofilelsnappsattributesbinding
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsnappsprofile_lsnappsattributes_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

