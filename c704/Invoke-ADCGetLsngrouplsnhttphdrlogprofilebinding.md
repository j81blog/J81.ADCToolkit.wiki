# Invoke-ADCGetLsngrouplsnhttphdrlogprofilebinding

## SYNOPSIS
Get Lsn configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLsngrouplsnhttphdrlogprofilebinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLsngrouplsnhttphdrlogprofilebinding [-Groupname <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetLsngrouplsnhttphdrlogprofilebinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the lsnhttphdrlogprofile that can be bound to lsngroup.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLsngrouplsnhttphdrlogprofilebinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLsngrouplsnhttphdrlogprofilebinding -GetAll
```

Get all lsngroup_lsnhttphdrlogprofile_binding data.

### EXAMPLE 3
```
Invoke-ADCGetLsngrouplsnhttphdrlogprofilebinding -Count
```

Get the number of lsngroup_lsnhttphdrlogprofile_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetLsngrouplsnhttphdrlogprofilebinding -name <string>
```

Get lsngroup_lsnhttphdrlogprofile_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetLsngrouplsnhttphdrlogprofilebinding -Filter @{ 'name'='<value>' }
```

Get lsngroup_lsnhttphdrlogprofile_binding data with a filter.

## PARAMETERS

### -Groupname
Name for the LSN group.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the LSN group is created.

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
If specified, the count of the lsngroup_lsnhttphdrlogprofile_binding object(s) will be returned.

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
Retrieve all lsngroup_lsnhttphdrlogprofile_binding object(s).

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
File Name : Invoke-ADCGetLsngrouplsnhttphdrlogprofilebinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsngroup_lsnhttphdrlogprofile_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

