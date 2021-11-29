# Invoke-ADCGetLsnclientnetworkbinding

## SYNOPSIS
Get Lsn configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLsnclientnetworkbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLsnclientnetworkbinding [-Clientname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetLsnclientnetworkbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the network that can be bound to lsnclient.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLsnclientnetworkbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLsnclientnetworkbinding -GetAll
```

Get all lsnclient_network_binding data.

### EXAMPLE 3
```
Invoke-ADCGetLsnclientnetworkbinding -Count
```

Get the number of lsnclient_network_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetLsnclientnetworkbinding -name <string>
```

Get lsnclient_network_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetLsnclientnetworkbinding -Filter @{ 'name'='<value>' }
```

Get lsnclient_network_binding data with a filter.

## PARAMETERS

### -Clientname
Name for the LSN client entity.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the LSN client is created.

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
If specified, the count of the lsnclient_network_binding object(s) will be returned.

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
Retrieve all lsnclient_network_binding object(s).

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
File Name : Invoke-ADCGetLsnclientnetworkbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsnclient_network_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

