# Invoke-ADCGetNetprofilesrcportsetbinding

## SYNOPSIS
Get Network configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNetprofilesrcportsetbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetNetprofilesrcportsetbinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetNetprofilesrcportsetbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the srcportset that can be bound to netprofile.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNetprofilesrcportsetbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNetprofilesrcportsetbinding -GetAll
```

Get all netprofile_srcportset_binding data.

### EXAMPLE 3
```
Invoke-ADCGetNetprofilesrcportsetbinding -Count
```

Get the number of netprofile_srcportset_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetNetprofilesrcportsetbinding -name <string>
```

Get netprofile_srcportset_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetNetprofilesrcportsetbinding -Filter @{ 'name'='<value>' }
```

Get netprofile_srcportset_binding data with a filter.

## PARAMETERS

### -Name
Name of the netprofile to which to bind port ranges.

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
If specified, the count of the netprofile_srcportset_binding object(s) will be returned.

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
Retrieve all netprofile_srcportset_binding object(s).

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
File Name : Invoke-ADCGetNetprofilesrcportsetbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/netprofile_srcportset_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

