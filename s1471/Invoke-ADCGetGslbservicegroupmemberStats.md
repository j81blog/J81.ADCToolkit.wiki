# Invoke-ADCGetGslbservicegroupmemberStats

## SYNOPSIS
Get Global Server Load Balancing statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetGslbservicegroupmemberStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetGslbservicegroupmemberStats [-Servicegroupname <String>] [-Ip <String>] [-Servername <String>]
 [-Port <Int32>] [-Clearstats <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for GSLB service group entity resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetGslbservicegroupmemberStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetGslbservicegroupmemberStats -GetAll
```

Get all gslbservicegroupmember data.

### EXAMPLE 3
```
Invoke-ADCGetGslbservicegroupmemberStats -name <string>
```

Get gslbservicegroupmember object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetGslbservicegroupmemberStats -Filter @{ 'name'='<value>' }
```

Get gslbservicegroupmember data with a filter.

## PARAMETERS

### -Servicegroupname
Displays statistics for the specified GSLB service group.Name of the GSLB service group.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at sign (@), equal sign (=), and hyphen (-) characters.CLI Users: If the name includes one or more spaces, enclose the name in double or single quotation marks (for example, "my servicegroup" or 'my servicegroup').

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

### -Ip
IP address of the GSLB service group.
Mutually exclusive with the server name parameter.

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

### -Servername
Name of the server.
Mutually exclusive with the IP address parameter.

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

### -Port
Port number of the service group member. 
* in CLI is represented as 65535 in NITRO API

```yaml
Type: Int32
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clearstats
Clear the statsistics / counters. 
Possible values = basic, full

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
Retrieve all gslbservicegroupmember object(s).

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
File Name : Invoke-ADCGetGslbservicegroupmemberStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/gslb/gslbservicegroupmember/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

