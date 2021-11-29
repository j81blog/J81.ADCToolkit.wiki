# Invoke-ADCGetLsngroupStats

## SYNOPSIS
Get Lsn statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLsngroupStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLsngroupStats [-Groupname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for LSN group resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLsngroupStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLsngroupStats -GetAll
```

Get all lsngroup data.

### EXAMPLE 3
```
Invoke-ADCGetLsngroupStats -name <string>
```

Get lsngroup object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetLsngroupStats -Filter @{ 'name'='<value>' }
```

Get lsngroup data with a filter.

## PARAMETERS

### -Groupname
Name of the LSN Group.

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
Retrieve all lsngroup object(s).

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
File Name : Invoke-ADCGetLsngroupStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/lsn/lsngroup/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

