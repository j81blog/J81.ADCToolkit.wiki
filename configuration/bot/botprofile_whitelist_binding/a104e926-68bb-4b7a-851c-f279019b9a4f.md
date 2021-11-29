# Invoke-ADCGetBotprofilewhitelistbinding

## SYNOPSIS
Get Bot configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetBotprofilewhitelistbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetBotprofilewhitelistbinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetBotprofilewhitelistbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the whitelist that can be bound to botprofile.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetBotprofilewhitelistbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetBotprofilewhitelistbinding -GetAll
```

Get all botprofile_whitelist_binding data.

### EXAMPLE 3
```
Invoke-ADCGetBotprofilewhitelistbinding -Count
```

Get the number of botprofile_whitelist_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetBotprofilewhitelistbinding -name <string>
```

Get botprofile_whitelist_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetBotprofilewhitelistbinding -Filter @{ 'name'='<value>' }
```

Get botprofile_whitelist_binding data with a filter.

## PARAMETERS

### -Name
Name for the profile.
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.), pound (#), space ( ), at (@), equals (=), colon (:), and underscore (_) characters.
Cannot be changed after the profile is added.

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
If specified, the count of the botprofile_whitelist_binding object(s) will be returned.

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
Retrieve all botprofile_whitelist_binding object(s).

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
File Name : Invoke-ADCGetBotprofilewhitelistbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/bot/botprofile_whitelist_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

