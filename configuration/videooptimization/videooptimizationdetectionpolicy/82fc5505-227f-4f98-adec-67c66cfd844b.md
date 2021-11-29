# Invoke-ADCGetVideooptimizationdetectionpolicy

## SYNOPSIS
Get VideoOptimization configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVideooptimizationdetectionpolicy [-Filter <Hashtable>] [-GetAll] [-ViewSummary]
 [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetVideooptimizationdetectionpolicy [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetVideooptimizationdetectionpolicy [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetVideooptimizationdetectionpolicy [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for videooptimization detectionpolicy resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVideooptimizationdetectionpolicy
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVideooptimizationdetectionpolicy -GetAll
```

Get all videooptimizationdetectionpolicy data.

### EXAMPLE 3
```
Invoke-ADCGetVideooptimizationdetectionpolicy -Count
```

Get the number of videooptimizationdetectionpolicy objects.

### EXAMPLE 4
```
Invoke-ADCGetVideooptimizationdetectionpolicy -name <string>
```

Get videooptimizationdetectionpolicy object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetVideooptimizationdetectionpolicy -Filter @{ 'name'='<value>' }
```

Get videooptimizationdetectionpolicy data with a filter.

## PARAMETERS

### -Name
Name for the videooptimization detection policy.
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.) pound (#), space ( ), at (@), equals (=), colon (:), and underscore characters.Can be modified, removed or renamed.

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
If specified, the count of the videooptimizationdetectionpolicy object(s) will be returned.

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
Retrieve all videooptimizationdetectionpolicy object(s).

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
File Name : Invoke-ADCGetVideooptimizationdetectionpolicy
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/videooptimization/videooptimizationdetectionpolicy/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

