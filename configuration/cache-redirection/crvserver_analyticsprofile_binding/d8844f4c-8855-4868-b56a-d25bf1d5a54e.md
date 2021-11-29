# Invoke-ADCGetCrvserveranalyticsprofilebinding

## SYNOPSIS
Get Cache Redirection configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetCrvserveranalyticsprofilebinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetCrvserveranalyticsprofilebinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetCrvserveranalyticsprofilebinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the analyticsprofile that can be bound to crvserver.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetCrvserveranalyticsprofilebinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetCrvserveranalyticsprofilebinding -GetAll
```

Get all crvserver_analyticsprofile_binding data.

### EXAMPLE 3
```
Invoke-ADCGetCrvserveranalyticsprofilebinding -Count
```

Get the number of crvserver_analyticsprofile_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetCrvserveranalyticsprofilebinding -name <string>
```

Get crvserver_analyticsprofile_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetCrvserveranalyticsprofilebinding -Filter @{ 'name'='<value>' }
```

Get crvserver_analyticsprofile_binding data with a filter.

## PARAMETERS

### -Name
Name of the cache redirection virtual server to which to bind the cache redirection policy.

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
If specified, the count of the crvserver_analyticsprofile_binding object(s) will be returned.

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
Retrieve all crvserver_analyticsprofile_binding object(s).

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
File Name : Invoke-ADCGetCrvserveranalyticsprofilebinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cr/crvserver_analyticsprofile_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

