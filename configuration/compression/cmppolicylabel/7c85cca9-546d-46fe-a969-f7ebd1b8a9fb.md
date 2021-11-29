# Invoke-ADCGetCmppolicylabel

## SYNOPSIS
Get Compression configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetCmppolicylabel [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetCmppolicylabel [-Labelname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetCmppolicylabel [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetCmppolicylabel [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for compression policy label resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetCmppolicylabel
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetCmppolicylabel -GetAll
```

Get all cmppolicylabel data.

### EXAMPLE 3
```
Invoke-ADCGetCmppolicylabel -Count
```

Get the number of cmppolicylabel objects.

### EXAMPLE 4
```
Invoke-ADCGetCmppolicylabel -name <string>
```

Get cmppolicylabel object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetCmppolicylabel -Filter @{ 'name'='<value>' }
```

Get cmppolicylabel data with a filter.

## PARAMETERS

### -Labelname
Name of the HTTP compression policy label.
Must begin with a letter, number, or the underscore character (_).
Additional characters allowed, after the first character, are the hyphen (-), period (.) pound sign (#), space ( ), at sign (@), equals (=), and colon (:).
The name must be unique within the list of policy labels for compression policies.
Can be renamed after the policy label is created.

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
If specified, the count of the cmppolicylabel object(s) will be returned.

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
Retrieve all cmppolicylabel object(s).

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
File Name : Invoke-ADCGetCmppolicylabel
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cmp/cmppolicylabel/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

