# Invoke-ADCGetCsvserverspilloverpolicybinding

## SYNOPSIS
Get Content Switching configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetCsvserverspilloverpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetCsvserverspilloverpolicybinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetCsvserverspilloverpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the spilloverpolicy that can be bound to csvserver.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetCsvserverspilloverpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetCsvserverspilloverpolicybinding -GetAll
```

Get all csvserver_spilloverpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetCsvserverspilloverpolicybinding -Count
```

Get the number of csvserver_spilloverpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetCsvserverspilloverpolicybinding -name <string>
```

Get csvserver_spilloverpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetCsvserverspilloverpolicybinding -Filter @{ 'name'='<value>' }
```

Get csvserver_spilloverpolicy_binding data with a filter.

## PARAMETERS

### -Name
Name of the content switching virtual server to which the content switching policy applies.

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
If specified, the count of the csvserver_spilloverpolicy_binding object(s) will be returned.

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
Retrieve all csvserver_spilloverpolicy_binding object(s).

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
File Name : Invoke-ADCGetCsvserverspilloverpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cs/csvserver_spilloverpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

