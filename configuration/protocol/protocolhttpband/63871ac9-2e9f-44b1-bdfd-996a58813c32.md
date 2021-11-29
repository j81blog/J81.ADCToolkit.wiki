# Invoke-ADCGetProtocolhttpband

## SYNOPSIS
Get Protocol configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetProtocolhttpband [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetProtocolhttpband [-Type <String>] [-Nodeid <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for HTTP request/response band resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetProtocolhttpband
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetProtocolhttpband -GetAll
```

Get all protocolhttpband data.

### EXAMPLE 3
```
Invoke-ADCGetProtocolhttpband -name <string>
```

Get protocolhttpband object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetProtocolhttpband -Filter @{ 'name'='<value>' }
```

Get protocolhttpband data with a filter.

## PARAMETERS

### -Type
Type of statistics to display. 
Possible values = REQUEST, RESPONSE, MQTT_JUMBO_REQ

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
Retrieve all protocolhttpband object(s).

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
File Name : Invoke-ADCGetProtocolhttpband
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/protocol/protocolhttpband/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

