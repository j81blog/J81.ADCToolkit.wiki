# Invoke-ADCGetLsnlogprofile

## SYNOPSIS
Get Lsn configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLsnlogprofile [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLsnlogprofile [-Logprofilename <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetLsnlogprofile [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetLsnlogprofile [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for LSN logging Profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLsnlogprofile
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLsnlogprofile -GetAll
```

Get all lsnlogprofile data.

### EXAMPLE 3
```
Invoke-ADCGetLsnlogprofile -Count
```

Get the number of lsnlogprofile objects.

### EXAMPLE 4
```
Invoke-ADCGetLsnlogprofile -name <string>
```

Get lsnlogprofile object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetLsnlogprofile -Filter @{ 'name'='<value>' }
```

Get lsnlogprofile data with a filter.

## PARAMETERS

### -Logprofilename
The name of the logging Profile.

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
If specified, the count of the lsnlogprofile object(s) will be returned.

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
Retrieve all lsnlogprofile object(s).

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
File Name : Invoke-ADCGetLsnlogprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsnlogprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

