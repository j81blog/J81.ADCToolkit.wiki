# Invoke-ADCGetPcpmap

## SYNOPSIS
Get Pcp configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetPcpmap [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetPcpmap [-Nattype <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetPcpmap [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for server resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetPcpmap
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetPcpmap -GetAll
```

Get all pcpmap data.

### EXAMPLE 3
```
Invoke-ADCGetPcpmap -Count
```

Get the number of pcpmap objects.

### EXAMPLE 4
```
Invoke-ADCGetPcpmap -name <string>
```

Get pcpmap object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetPcpmap -Filter @{ 'name'='<value>' }
```

Get pcpmap data with a filter.

## PARAMETERS

### -Nattype
Type of sessions to be displayed. 
Possible values = NAT44, DS-Lite, NAT64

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
If specified, the count of the pcpmap object(s) will be returned.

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
Retrieve all pcpmap object(s).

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
File Name : Invoke-ADCGetPcpmap
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/pcp/pcpmap/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

