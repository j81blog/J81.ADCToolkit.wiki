# Invoke-ADCGetDnsrecordsStats

## SYNOPSIS
Get Domain Name Service statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetDnsrecordsStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetDnsrecordsStats [-Dnsrecordtype <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Read/write properties

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetDnsrecordsStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetDnsrecordsStats -GetAll
```

Get all dnsrecords data.

### EXAMPLE 3
```
Invoke-ADCGetDnsrecordsStats -name <string>
```

Get dnsrecords object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetDnsrecordsStats -Filter @{ 'name'='<value>' }
```

Get dnsrecords data with a filter.

## PARAMETERS

### -Dnsrecordtype
Display statistics for the specified DNS record or query type or, if a record or query type is not specified, statistics for all record types supported on the Citrix ADC.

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
Retrieve all dnsrecords object(s).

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
File Name : Invoke-ADCGetDnsrecordsStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/dns/dnsrecords/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

