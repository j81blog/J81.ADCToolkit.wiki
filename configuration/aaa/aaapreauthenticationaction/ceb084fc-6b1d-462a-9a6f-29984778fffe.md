# Invoke-ADCGetAaapreauthenticationaction

## SYNOPSIS
Get AAA configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAaapreauthenticationaction [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAaapreauthenticationaction [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetAaapreauthenticationaction [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetAaapreauthenticationaction [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for pre authentication action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAaapreauthenticationaction
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAaapreauthenticationaction -GetAll
```

Get all aaapreauthenticationaction data.

### EXAMPLE 3
```
Invoke-ADCGetAaapreauthenticationaction -Count
```

Get the number of aaapreauthenticationaction objects.

### EXAMPLE 4
```
Invoke-ADCGetAaapreauthenticationaction -name <string>
```

Get aaapreauthenticationaction object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetAaapreauthenticationaction -Filter @{ 'name'='<value>' }
```

Get aaapreauthenticationaction data with a filter.

## PARAMETERS

### -Name
Name for the preauthentication action.
Must begin with a letter, number, or the underscore character (_), and must consist only of letters, numbers, and the hyphen (-), period (.) pound (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after preauthentication action is created.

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
If specified, the count of the aaapreauthenticationaction object(s) will be returned.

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
Retrieve all aaapreauthenticationaction object(s).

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
File Name : Invoke-ADCGetAaapreauthenticationaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/aaa/aaapreauthenticationaction/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

