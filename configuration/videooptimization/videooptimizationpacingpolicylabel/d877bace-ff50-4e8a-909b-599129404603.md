# Invoke-ADCGetVideooptimizationpacingpolicylabel

## SYNOPSIS
Get VideoOptimization configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVideooptimizationpacingpolicylabel [-Filter <Hashtable>] [-GetAll] [-ViewSummary]
 [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetVideooptimizationpacingpolicylabel [-Labelname <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetVideooptimizationpacingpolicylabel [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetVideooptimizationpacingpolicylabel [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for videooptimization pacing policy label resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVideooptimizationpacingpolicylabel
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVideooptimizationpacingpolicylabel -GetAll
```

Get all videooptimizationpacingpolicylabel data.

### EXAMPLE 3
```
Invoke-ADCGetVideooptimizationpacingpolicylabel -Count
```

Get the number of videooptimizationpacingpolicylabel objects.

### EXAMPLE 4
```
Invoke-ADCGetVideooptimizationpacingpolicylabel -name <string>
```

Get videooptimizationpacingpolicylabel object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetVideooptimizationpacingpolicylabel -Filter @{ 'name'='<value>' }
```

Get videooptimizationpacingpolicylabel data with a filter.

## PARAMETERS

### -Labelname
Name for the Video optimization pacing policy label.
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period ( 
.) hash (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after the videooptimization pacing policy label is added.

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
If specified, the count of the videooptimizationpacingpolicylabel object(s) will be returned.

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
Retrieve all videooptimizationpacingpolicylabel object(s).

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

### -ViewSummary
When specified, only a summary of information is returned.

```yaml
Type: SwitchParameter
Parameter Sets: GetAll, Get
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
File Name : Invoke-ADCGetVideooptimizationpacingpolicylabel
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/videooptimization/videooptimizationpacingpolicylabel/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

