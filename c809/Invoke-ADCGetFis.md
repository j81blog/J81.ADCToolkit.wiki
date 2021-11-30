# Invoke-ADCGetFis

## SYNOPSIS
Get Network configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetFis [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetFis [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetFis [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetFis [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for "FIS" resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetFis
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetFis -GetAll
```

Get all fis data.

### EXAMPLE 3
```
Invoke-ADCGetFis -Count
```

Get the number of fis objects.

### EXAMPLE 4
```
Invoke-ADCGetFis -name <string>
```

Get fis object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetFis -Filter @{ 'name'='<value>' }
```

Get fis data with a filter.

## PARAMETERS

### -Name
Name for the FIS to be created.
Leading character must be a number or letter.
Other characters allowed, after the first character, are @ _ - .
(period) : (colon) # and space ( ).
Note: In a cluster setup, the FIS name on each node must be unique.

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
If specified, the count of the fis object(s) will be returned.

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
Retrieve all fis object(s).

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
File Name : Invoke-ADCGetFis
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/fis/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

