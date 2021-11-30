# Invoke-ADCGetTransformpolicylabelbinding

## SYNOPSIS
Get Transform configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetTransformpolicylabelbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetTransformpolicylabelbinding [-Labelname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to transformpolicylabel.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetTransformpolicylabelbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetTransformpolicylabelbinding -GetAll
```

Get all transformpolicylabel_binding data.

### EXAMPLE 3
```
Invoke-ADCGetTransformpolicylabelbinding -name <string>
```

Get transformpolicylabel_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetTransformpolicylabelbinding -Filter @{ 'name'='<value>' }
```

Get transformpolicylabel_binding data with a filter.

## PARAMETERS

### -Labelname
Name for the policy label.
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.) pound (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Can be changed after the URL Transformation policy label is added.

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
Retrieve all transformpolicylabel_binding object(s).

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
File Name : Invoke-ADCGetTransformpolicylabelbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/transform/transformpolicylabel_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

