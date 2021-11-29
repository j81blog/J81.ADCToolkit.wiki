# Invoke-ADCGetAppqoepolicybinding

## SYNOPSIS
Get Appqoe configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAppqoepolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAppqoepolicybinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to appqoepolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAppqoepolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAppqoepolicybinding -GetAll
```

Get all appqoepolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAppqoepolicybinding -name <string>
```

Get appqoepolicy_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetAppqoepolicybinding -Filter @{ 'name'='<value>' }
```

Get appqoepolicy_binding data with a filter.

## PARAMETERS

### -Name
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
Retrieve all appqoepolicy_binding object(s).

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
File Name : Invoke-ADCGetAppqoepolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appqoe/appqoepolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

