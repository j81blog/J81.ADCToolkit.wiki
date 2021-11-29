# Invoke-ADCGetSystemcounters

## SYNOPSIS
Get System configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSystemcounters [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetSystemcounters [-Countergroup <String>] [-Datasource <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for counters resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSystemcounters
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSystemcounters -GetAll
```

Get all systemcounters data.

### EXAMPLE 3
```
Invoke-ADCGetSystemcounters -name <string>
```

Get systemcounters object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetSystemcounters -Filter @{ 'name'='<value>' }
```

Get systemcounters data with a filter.

## PARAMETERS

### -Countergroup
Specify the (counter) group name which contains all the counters specific tot his particular group.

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
Retrieve all systemcounters object(s).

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
File Name : Invoke-ADCGetSystemcounters
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/system/systemcounters/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

