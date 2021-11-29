# Invoke-ADCGetSystemcountergroup

## SYNOPSIS
Get System configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSystemcountergroup [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetSystemcountergroup [-Datasource <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for counter group resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSystemcountergroup
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSystemcountergroup -GetAll
```

Get all systemcountergroup data.

### EXAMPLE 3
```
Invoke-ADCGetSystemcountergroup -name <string>
```

Get systemcountergroup object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetSystemcountergroup -Filter @{ 'name'='<value>' }
```

Get systemcountergroup data with a filter.

## PARAMETERS

### -Datasource
Specifies the source which contains all the stored counter values.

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
Retrieve all systemcountergroup object(s).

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
File Name : Invoke-ADCGetSystemcountergroup
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/system/systemcountergroup/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

