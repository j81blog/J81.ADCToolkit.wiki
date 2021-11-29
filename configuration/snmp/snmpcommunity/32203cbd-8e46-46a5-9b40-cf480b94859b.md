# Invoke-ADCGetSnmpcommunity

## SYNOPSIS
Get SNMP configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSnmpcommunity [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetSnmpcommunity [-Communityname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetSnmpcommunity [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetSnmpcommunity [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for community resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSnmpcommunity
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSnmpcommunity -GetAll
```

Get all snmpcommunity data.

### EXAMPLE 3
```
Invoke-ADCGetSnmpcommunity -Count
```

Get the number of snmpcommunity objects.

### EXAMPLE 4
```
Invoke-ADCGetSnmpcommunity -name <string>
```

Get snmpcommunity object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetSnmpcommunity -Filter @{ 'name'='<value>' }
```

Get snmpcommunity data with a filter.

## PARAMETERS

### -Communityname
The SNMP community string.
Can consist of 1 to 31 characters that include uppercase and lowercase letters,numbers and special characters.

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
If specified, the count of the snmpcommunity object(s) will be returned.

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
Retrieve all snmpcommunity object(s).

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
File Name : Invoke-ADCGetSnmpcommunity
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/snmp/snmpcommunity/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

