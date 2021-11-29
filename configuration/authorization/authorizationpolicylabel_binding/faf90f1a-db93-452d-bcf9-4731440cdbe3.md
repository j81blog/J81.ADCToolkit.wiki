# Invoke-ADCGetAuthorizationpolicylabelbinding

## SYNOPSIS
Get Authorization configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAuthorizationpolicylabelbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAuthorizationpolicylabelbinding [-Labelname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to authorizationpolicylabel.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAuthorizationpolicylabelbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAuthorizationpolicylabelbinding -GetAll
```

Get all authorizationpolicylabel_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAuthorizationpolicylabelbinding -name <string>
```

Get authorizationpolicylabel_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetAuthorizationpolicylabelbinding -Filter @{ 'name'='<value>' }
```

Get authorizationpolicylabel_binding data with a filter.

## PARAMETERS

### -Labelname
Name of the authorization policy label.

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
Retrieve all authorizationpolicylabel_binding object(s).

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
File Name : Invoke-ADCGetAuthorizationpolicylabelbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authorization/authorizationpolicylabel_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

