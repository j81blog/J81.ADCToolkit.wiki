# Invoke-ADCGetAuthenticationstorefrontauthaction

## SYNOPSIS
Get Authentication configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAuthenticationstorefrontauthaction [-Filter <Hashtable>] [-GetAll] [-ViewSummary]
 [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAuthenticationstorefrontauthaction [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetAuthenticationstorefrontauthaction [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetAuthenticationstorefrontauthaction [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Storefront authentication action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAuthenticationstorefrontauthaction
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAuthenticationstorefrontauthaction -GetAll
```

Get all authenticationstorefrontauthaction data.

### EXAMPLE 3
```
Invoke-ADCGetAuthenticationstorefrontauthaction -Count
```

Get the number of authenticationstorefrontauthaction objects.

### EXAMPLE 4
```
Invoke-ADCGetAuthenticationstorefrontauthaction -name <string>
```

Get authenticationstorefrontauthaction object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetAuthenticationstorefrontauthaction -Filter @{ 'name'='<value>' }
```

Get authenticationstorefrontauthaction data with a filter.

## PARAMETERS

### -Name
Name for the Storefront Authentication action. 
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.) pound (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after the profile is created.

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
If specified, the count of the authenticationstorefrontauthaction object(s) will be returned.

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
Retrieve all authenticationstorefrontauthaction object(s).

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

### -ViewSummary
When specified, only a summary of information is returned.

```yaml
Type: SwitchParameter
Parameter Sets: GetAll, Get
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
File Name : Invoke-ADCGetAuthenticationstorefrontauthaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationstorefrontauthaction/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

