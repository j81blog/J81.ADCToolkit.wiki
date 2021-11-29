# Invoke-ADCGetSslwrapkey

## SYNOPSIS
Get SSL configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSslwrapkey [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetSslwrapkey [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for WRAP key resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSslwrapkey
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSslwrapkey -GetAll
```

Get all sslwrapkey data.

### EXAMPLE 3
```
Invoke-ADCGetSslwrapkey -Count
```

Get the number of sslwrapkey objects.

### EXAMPLE 4
```
Invoke-ADCGetSslwrapkey -name <string>
```

Get sslwrapkey object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetSslwrapkey -Filter @{ 'name'='<value>' }
```

Get sslwrapkey data with a filter.

## PARAMETERS

### -Count
If specified, the count of the sslwrapkey object(s) will be returned.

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
Retrieve all sslwrapkey object(s).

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
File Name : Invoke-ADCGetSslwrapkey
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslwrapkey/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

