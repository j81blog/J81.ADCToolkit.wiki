# Invoke-ADCGetVpnicaconnection

## SYNOPSIS
Get SSL VPN configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVpnicaconnection [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetVpnicaconnection [-Username <String>] [-Transproto <String>] [-Nodeid <Double>]
 [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetVpnicaconnection [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for active ica connections resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVpnicaconnection
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVpnicaconnection -GetAll
```

Get all vpnicaconnection data.

### EXAMPLE 3
```
Invoke-ADCGetVpnicaconnection -Count
```

Get the number of vpnicaconnection objects.

### EXAMPLE 4
```
Invoke-ADCGetVpnicaconnection -name <string>
```

Get vpnicaconnection object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetVpnicaconnection -Filter @{ 'name'='<value>' }
```

Get vpnicaconnection data with a filter.

## PARAMETERS

### -Username
User name for which to display connections.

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

### -Transproto
Transport type for the existing Existing ICA conenction. 
Possible values = TCP, UDP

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
If specified, the count of the vpnicaconnection object(s) will be returned.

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
Retrieve all vpnicaconnection object(s).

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
File Name : Invoke-ADCGetVpnicaconnection
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/vpn/vpnicaconnection/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

