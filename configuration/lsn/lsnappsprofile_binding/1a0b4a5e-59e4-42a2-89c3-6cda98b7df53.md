# Invoke-ADCGetLsnappsprofilebinding

## SYNOPSIS
Get Lsn configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLsnappsprofilebinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLsnappsprofilebinding [-Appsprofilename <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to lsnappsprofile.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLsnappsprofilebinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLsnappsprofilebinding -GetAll
```

Get all lsnappsprofile_binding data.

### EXAMPLE 3
```
Invoke-ADCGetLsnappsprofilebinding -name <string>
```

Get lsnappsprofile_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetLsnappsprofilebinding -Filter @{ 'name'='<value>' }
```

Get lsnappsprofile_binding data with a filter.

## PARAMETERS

### -Appsprofilename
Name for the LSN application profile.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the LSN application profile is created.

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
Retrieve all lsnappsprofile_binding object(s).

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
File Name : Invoke-ADCGetLsnappsprofilebinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsnappsprofile_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

