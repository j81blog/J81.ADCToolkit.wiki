# Invoke-ADCGetAppfwprofilecsrftagbinding

## SYNOPSIS
Get Application Firewall configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAppfwprofilecsrftagbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAppfwprofilecsrftagbinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetAppfwprofilecsrftagbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the csrftag that can be bound to appfwprofile.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAppfwprofilecsrftagbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAppfwprofilecsrftagbinding -GetAll
```

Get all appfwprofile_csrftag_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAppfwprofilecsrftagbinding -Count
```

Get the number of appfwprofile_csrftag_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetAppfwprofilecsrftagbinding -name <string>
```

Get appfwprofile_csrftag_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetAppfwprofilecsrftagbinding -Filter @{ 'name'='<value>' }
```

Get appfwprofile_csrftag_binding data with a filter.

## PARAMETERS

### -Name
Name of the profile to which to bind an exemption or rule.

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
If specified, the count of the appfwprofile_csrftag_binding object(s) will be returned.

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
Retrieve all appfwprofile_csrftag_binding object(s).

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
File Name : Invoke-ADCGetAppfwprofilecsrftagbinding
Version   : v2111.2111
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appfw/appfwprofile_csrftag_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

