# Invoke-ADCGetAppfwurlencodedformcontenttype

## SYNOPSIS
Get Application Firewall configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAppfwurlencodedformcontenttype [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAppfwurlencodedformcontenttype [-Urlencodedformcontenttypevalue <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetAppfwurlencodedformcontenttype [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetAppfwurlencodedformcontenttype [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Urlencoded form content type resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAppfwurlencodedformcontenttype
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAppfwurlencodedformcontenttype -GetAll
```

Get all appfwurlencodedformcontenttype data.

### EXAMPLE 3
```
Invoke-ADCGetAppfwurlencodedformcontenttype -Count
```

Get the number of appfwurlencodedformcontenttype objects.

### EXAMPLE 4
```
Invoke-ADCGetAppfwurlencodedformcontenttype -name <string>
```

Get appfwurlencodedformcontenttype object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetAppfwurlencodedformcontenttype -Filter @{ 'name'='<value>' }
```

Get appfwurlencodedformcontenttype data with a filter.

## PARAMETERS

### -Urlencodedformcontenttypevalue
Content type to be classified as urlencoded form.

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
If specified, the count of the appfwurlencodedformcontenttype object(s) will be returned.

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
Retrieve all appfwurlencodedformcontenttype object(s).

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
File Name : Invoke-ADCGetAppfwurlencodedformcontenttype
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appfw/appfwurlencodedformcontenttype/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

