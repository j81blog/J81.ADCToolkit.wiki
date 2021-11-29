# Invoke-ADCGetLsnsipalgcallbinding

## SYNOPSIS
Get Lsn configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLsnsipalgcallbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLsnsipalgcallbinding [-Callid <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to lsnsipalgcall.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLsnsipalgcallbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLsnsipalgcallbinding -GetAll
```

Get all lsnsipalgcall_binding data.

### EXAMPLE 3
```
Invoke-ADCGetLsnsipalgcallbinding -name <string>
```

Get lsnsipalgcall_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetLsnsipalgcallbinding -Filter @{ 'name'='<value>' }
```

Get lsnsipalgcall_binding data with a filter.

## PARAMETERS

### -Callid
Call ID for the SIP call.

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
Retrieve all lsnsipalgcall_binding object(s).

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
File Name : Invoke-ADCGetLsnsipalgcallbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsnsipalgcall_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

