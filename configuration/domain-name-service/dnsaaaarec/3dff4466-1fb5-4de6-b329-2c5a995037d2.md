# Invoke-ADCGetDnsaaaarec

## SYNOPSIS
Get Domain Name Service configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetDnsaaaarec [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetDnsaaaarec [-Hostname <String>] [-Ipv6address <String>] [-Type <String>] [-Nodeid <Double>]
 [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetDnsaaaarec [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for IPv6 address type record resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetDnsaaaarec
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetDnsaaaarec -GetAll
```

Get all dnsaaaarec data.

### EXAMPLE 3
```
Invoke-ADCGetDnsaaaarec -Count
```

Get the number of dnsaaaarec objects.

### EXAMPLE 4
```
Invoke-ADCGetDnsaaaarec -name <string>
```

Get dnsaaaarec object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetDnsaaaarec -Filter @{ 'name'='<value>' }
```

Get dnsaaaarec data with a filter.

## PARAMETERS

### -Hostname
Domain name.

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

### -Ipv6address
One or more IPv6 addresses to assign to the domain name.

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

### -Type
Type of records to display.
Available settings function as follows: 
* ADNS - Display all authoritative address records. 
* PROXY - Display all proxy address records. 
* ALL - Display all address records. 
Possible values = ALL, ADNS, PROXY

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

### -Nodeid
Unique number that identifies the cluster node.

```yaml
Type: Double
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Count
If specified, the count of the dnsaaaarec object(s) will be returned.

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
Retrieve all dnsaaaarec object(s).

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
File Name : Invoke-ADCGetDnsaaaarec
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/dns/dnsaaaarec/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

