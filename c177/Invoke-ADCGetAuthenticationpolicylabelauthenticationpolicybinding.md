# Invoke-ADCGetAuthenticationpolicylabelauthenticationpolicybinding

## SYNOPSIS
Get Authentication configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAuthenticationpolicylabelauthenticationpolicybinding [-Filter <Hashtable>] [-GetAll]
 [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAuthenticationpolicylabelauthenticationpolicybinding [-Labelname <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetAuthenticationpolicylabelauthenticationpolicybinding [-Count] [-Filter <Hashtable>]
 [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the authenticationpolicy that can be bound to authenticationpolicylabel.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAuthenticationpolicylabelauthenticationpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAuthenticationpolicylabelauthenticationpolicybinding -GetAll
```

Get all authenticationpolicylabel_authenticationpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAuthenticationpolicylabelauthenticationpolicybinding -Count
```

Get the number of authenticationpolicylabel_authenticationpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetAuthenticationpolicylabelauthenticationpolicybinding -name <string>
```

Get authenticationpolicylabel_authenticationpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetAuthenticationpolicylabelauthenticationpolicybinding -Filter @{ 'name'='<value>' }
```

Get authenticationpolicylabel_authenticationpolicy_binding data with a filter.

## PARAMETERS

### -Labelname
Name of the authentication policy label to which to bind the policy.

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
If specified, the count of the authenticationpolicylabel_authenticationpolicy_binding object(s) will be returned.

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
Retrieve all authenticationpolicylabel_authenticationpolicy_binding object(s).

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
File Name : Invoke-ADCGetAuthenticationpolicylabelauthenticationpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationpolicylabel_authenticationpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

