# Invoke-ADCGetLbvservervideooptimizationpacingpolicybinding

## SYNOPSIS
Get Load Balancing configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLbvservervideooptimizationpacingpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLbvservervideooptimizationpacingpolicybinding [-Name <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetLbvservervideooptimizationpacingpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the videooptimizationpacingpolicy that can be bound to lbvserver.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLbvservervideooptimizationpacingpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLbvservervideooptimizationpacingpolicybinding -GetAll
```

Get all lbvserver_videooptimizationpacingpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetLbvservervideooptimizationpacingpolicybinding -Count
```

Get the number of lbvserver_videooptimizationpacingpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetLbvservervideooptimizationpacingpolicybinding -name <string>
```

Get lbvserver_videooptimizationpacingpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetLbvservervideooptimizationpacingpolicybinding -Filter @{ 'name'='<value>' }
```

Get lbvserver_videooptimizationpacingpolicy_binding data with a filter.

## PARAMETERS

### -Name
Name for the virtual server.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at sign (@), equal sign (=), and hyphen (-) characters.
Can be changed after the virtual server is created.
CLI Users: If the name includes one or more spaces, enclose the name in double or single quotation marks (for example, "my vserver" or 'my vserver').
.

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
If specified, the count of the lbvserver_videooptimizationpacingpolicy_binding object(s) will be returned.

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
Retrieve all lbvserver_videooptimizationpacingpolicy_binding object(s).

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
File Name : Invoke-ADCGetLbvservervideooptimizationpacingpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lb/lbvserver_videooptimizationpacingpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

