# Invoke-ADCGetUrlfilteringcategories

## SYNOPSIS
Get Urlfiltering configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetUrlfilteringcategories [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetUrlfilteringcategories [-Group <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Categories resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetUrlfilteringcategories
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetUrlfilteringcategories -GetAll
```

Get all urlfilteringcategories data.

### EXAMPLE 3
```
Invoke-ADCGetUrlfilteringcategories -name <string>
```

Get urlfilteringcategories object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetUrlfilteringcategories -Filter @{ 'name'='<value>' }
```

Get urlfilteringcategories data with a filter.

## PARAMETERS

### -Group
URL Filtering SDK Category per Group.

```yaml
Type: String
Parameter Sets: GetByArgument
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
Retrieve all urlfilteringcategories object(s).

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
File Name : Invoke-ADCGetUrlfilteringcategories
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/urlfiltering/urlfilteringcategories/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

