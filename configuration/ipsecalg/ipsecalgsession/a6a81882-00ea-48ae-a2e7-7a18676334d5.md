# Invoke-ADCGetIpsecalgsession

## SYNOPSIS
Get Ipsecalg configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetIpsecalgsession [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetIpsecalgsession [-Sourceip_alg <String>] [-Natip_alg <String>] [-Destip_alg <String>]
 [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetIpsecalgsession [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for IPSEC ALG session resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetIpsecalgsession
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetIpsecalgsession -GetAll
```

Get all ipsecalgsession data.

### EXAMPLE 3
```
Invoke-ADCGetIpsecalgsession -Count
```

Get the number of ipsecalgsession objects.

### EXAMPLE 4
```
Invoke-ADCGetIpsecalgsession -name <string>
```

Get ipsecalgsession object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetIpsecalgsession -Filter @{ 'name'='<value>' }
```

Get ipsecalgsession data with a filter.

## PARAMETERS

### -Sourceip_alg
Original Source IP address.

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

### -Natip_alg
Natted Source IP address.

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

### -Destip_alg
Destination IP address.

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

### -Count
If specified, the count of the ipsecalgsession object(s) will be returned.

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
Retrieve all ipsecalgsession object(s).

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
File Name : Invoke-ADCGetIpsecalgsession
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ipsecalg/ipsecalgsession/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

