# Invoke-ADCGetAuthenticationloginschemapolicyauthenticationvserverbinding

## SYNOPSIS
Get Authentication configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAuthenticationloginschemapolicyauthenticationvserverbinding [-Filter <Hashtable>] [-GetAll]
 [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAuthenticationloginschemapolicyauthenticationvserverbinding [-Name <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetAuthenticationloginschemapolicyauthenticationvserverbinding [-Count] [-Filter <Hashtable>]
 [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the authenticationvserver that can be bound to authenticationloginschemapolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAuthenticationloginschemapolicyauthenticationvserverbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAuthenticationloginschemapolicyauthenticationvserverbinding -GetAll
```

Get all authenticationloginschemapolicy_authenticationvserver_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAuthenticationloginschemapolicyauthenticationvserverbinding -Count
```

Get the number of authenticationloginschemapolicy_authenticationvserver_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetAuthenticationloginschemapolicyauthenticationvserverbinding -name <string>
```

Get authenticationloginschemapolicy_authenticationvserver_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetAuthenticationloginschemapolicyauthenticationvserverbinding -Filter @{ 'name'='<value>' }
```

Get authenticationloginschemapolicy_authenticationvserver_binding data with a filter.

## PARAMETERS

### -Name
Name of the LoginSchema policy for which to display detailed information.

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
If specified, the count of the authenticationloginschemapolicy_authenticationvserver_binding object(s) will be returned.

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
Retrieve all authenticationloginschemapolicy_authenticationvserver_binding object(s).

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
File Name : Invoke-ADCGetAuthenticationloginschemapolicyauthenticationvserverbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationloginschemapolicy_authenticationvserver_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

