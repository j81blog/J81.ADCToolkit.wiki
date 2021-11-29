# Invoke-ADCGetAuthenticationradiuspolicybinding

## SYNOPSIS
Get Authentication configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAuthenticationradiuspolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAuthenticationradiuspolicybinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to authenticationradiuspolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAuthenticationradiuspolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAuthenticationradiuspolicybinding -GetAll
```

Get all authenticationradiuspolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAuthenticationradiuspolicybinding -name <string>
```

Get authenticationradiuspolicy_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetAuthenticationradiuspolicybinding -Filter @{ 'name'='<value>' }
```

Get authenticationradiuspolicy_binding data with a filter.

## PARAMETERS

### -Name
Name of the RADIUS authentication policy.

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
Retrieve all authenticationradiuspolicy_binding object(s).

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
File Name : Invoke-ADCGetAuthenticationradiuspolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationradiuspolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

