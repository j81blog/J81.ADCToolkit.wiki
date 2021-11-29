# Invoke-ADCUpdateGslbsite

## SYNOPSIS
Update Global Server Load Balancing configuration Object.

## SYNTAX

```
Invoke-ADCUpdateGslbsite [-Sitename] <String> [[-Metricexchange] <String>] [[-Nwmetricexchange] <String>]
 [[-Sessionexchange] <String>] [[-Triggermonitor] <String>] [[-Naptrreplacementsuffix] <String>]
 [[-Backupparentlist] <String[]>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for GSLB site resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateGslbsite -sitename <string>
```

An example how to update gslbsite configuration Object(s).

## PARAMETERS

### -Sitename
Name for the GSLB site.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the virtual server is created. 
CLI Users: If the name includes one or more spaces, enclose the name in double or single quotation marks (for example, "my gslbsite" or 'my gslbsite').

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Metricexchange
Exchange metrics with other sites.
Metrics are exchanged by using Metric Exchange Protocol (MEP).
The appliances in the GSLB setup exchange health information once every second. 
If you disable metrics exchange, you can use only static load balancing methods (such as round robin, static proximity, or the hash-based methods), and if you disable metrics exchange when a dynamic load balancing method (such as least connection) is in operation, the appliance falls back to round robin.
Also, if you disable metrics exchange, you must use a monitor to determine the state of GSLB services.
Otherwise, the service is marked as DOWN. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Nwmetricexchange
Exchange, with other GSLB sites, network metrics such as round-trip time (RTT), learned from communications with various local DNS (LDNS) servers used by clients.
RTT information is used in the dynamic RTT load balancing method, and is exchanged every 5 seconds. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sessionexchange
Exchange persistent session entries with other GSLB sites every five seconds. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Triggermonitor
Specify the conditions under which the GSLB service must be monitored by a monitor, if one is bound.
Available settings function as follows: 
* ALWAYS - Monitor the GSLB service at all times. 
* MEPDOWN - Monitor the GSLB service only when the exchange of metrics through the Metrics Exchange Protocol (MEP) is disabled. 
MEPDOWN_SVCDOWN - Monitor the service in either of the following situations: 
* The exchange of metrics through MEP is disabled. 
* The exchange of metrics through MEP is enabled but the status of the service, learned through metrics exchange, is DOWN. 
Possible values = ALWAYS, MEPDOWN, MEPDOWN_SVCDOWN

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Naptrreplacementsuffix
The naptr replacement suffix configured here will be used to construct the naptr replacement field in NAPTR record.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Backupparentlist
The list of backup gslb sites configured in preferred order.
Need to be parent gsb sites.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created gslbsite item.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCUpdateGslbsite
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/gslb/gslbsite/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

