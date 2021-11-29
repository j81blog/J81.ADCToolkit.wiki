# Invoke-ADCGetNsrollbackcmd

## SYNOPSIS
Get NS configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNsrollbackcmd [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetNsrollbackcmd [-Filename <String>] [-Outtype <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Generate rollback commands resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNsrollbackcmd
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNsrollbackcmd -GetAll
```

Get all nsrollbackcmd data.

### EXAMPLE 3
```
Invoke-ADCGetNsrollbackcmd -name <string>
```

Get nsrollbackcmd object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetNsrollbackcmd -Filter @{ 'name'='<value>' }
```

Get nsrollbackcmd data with a filter.

## PARAMETERS

### -Filename
File that contains the commands for which the rollback commands must be generated.
Specify the full path of the file name.

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Outtype
Format in which the rollback commands must be generated. 
Possible values = cli, xml

```yaml
Type: String
Parameter Sets: GetByArgument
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
Retrieve all nsrollbackcmd object(s).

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
File Name : Invoke-ADCGetNsrollbackcmd
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsrollbackcmd/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

