# Invoke-ADCGetLbvservercontentinspectionpolicybinding

## SYNOPSIS
Get Load Balancing configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLbvservercontentinspectionpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLbvservercontentinspectionpolicybinding [-Name <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetLbvservercontentinspectionpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the contentinspectionpolicy that can be bound to lbvserver.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLbvservercontentinspectionpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLbvservercontentinspectionpolicybinding -GetAll
```

Get all lbvserver_contentinspectionpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetLbvservercontentinspectionpolicybinding -Count
```

Get the number of lbvserver_contentinspectionpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetLbvservercontentinspectionpolicybinding -name <string>
```

Get lbvserver_contentinspectionpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetLbvservercontentinspectionpolicybinding -Filter @{ 'name'='<value>' }
```

Get lbvserver_contentinspectionpolicy_binding data with a filter.

## PARAMETERS

### -Name
Name for the virtual server.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at sign (@), equal sign (=), and hyphen (-) characters.
Can be changed after the virtual server is created.
CLI Users: If the name includes one or more spaces, enclose the name in double or single quotation marks (for example, "my vserver" or 'my vserver').
.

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
If specified, the count of the lbvserver_contentinspectionpolicy_binding object(s) will be returned.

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
Retrieve all lbvserver_contentinspectionpolicy_binding object(s).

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
File Name : Invoke-ADCGetLbvservercontentinspectionpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lb/lbvserver_contentinspectionpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

