# Invoke-ADCGetCmppolicylabelbinding

## SYNOPSIS
Get Compression configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetCmppolicylabelbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetCmppolicylabelbinding [-Labelname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to cmppolicylabel.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetCmppolicylabelbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetCmppolicylabelbinding -GetAll
```

Get all cmppolicylabel_binding data.

### EXAMPLE 3
```
Invoke-ADCGetCmppolicylabelbinding -name <string>
```

Get cmppolicylabel_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetCmppolicylabelbinding -Filter @{ 'name'='<value>' }
```

Get cmppolicylabel_binding data with a filter.

## PARAMETERS

### -Labelname
Name of the HTTP compression policy label for which to display details.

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
Retrieve all cmppolicylabel_binding object(s).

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
File Name : Invoke-ADCGetCmppolicylabelbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cmp/cmppolicylabel_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

