# Invoke-ADCGetResponderglobalbinding

## SYNOPSIS
Get Responder configuration object(s).

## SYNTAX

```
Invoke-ADCGetResponderglobalbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to responderglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetResponderglobalbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetResponderglobalbinding -GetAll
```

Get all responderglobal_binding data.

### EXAMPLE 3
```
Invoke-ADCGetResponderglobalbinding -name <string>
```

Get responderglobal_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetResponderglobalbinding -Filter @{ 'name'='<value>' }
```

Get responderglobal_binding data with a filter.

## PARAMETERS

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
Retrieve all responderglobal_binding object(s).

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCGetResponderglobalbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/responder/responderglobal_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

