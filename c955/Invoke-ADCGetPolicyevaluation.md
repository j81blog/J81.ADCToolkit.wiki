# Invoke-ADCGetPolicyevaluation

## SYNOPSIS
Get Policy configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetPolicyevaluation [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetPolicyevaluation [-Expression <String>] [-Action <String>] [-Type <String>] [-Input <String>]
 [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for expr evaluation resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetPolicyevaluation
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetPolicyevaluation -GetAll
```

Get all policyevaluation data.

### EXAMPLE 3
```
Invoke-ADCGetPolicyevaluation -Count
```

Get the number of policyevaluation objects.

### EXAMPLE 4
```
Invoke-ADCGetPolicyevaluation -name <string>
```

Get policyevaluation object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetPolicyevaluation -Filter @{ 'name'='<value>' }
```

Get policyevaluation data with a filter.

## PARAMETERS

### -Expression
Expression string.
For example: http.req.body(100).contains("this").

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

### -Action
Rewrite action name.
Supported rewrite action types are: 
-delete 
-delete_all 
-delete_http_header 
-insert_after 
-insert_after_all 
-insert_before 
-insert_before_all 
-insert_http_header 
-replace 
-replace_all 
.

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

### -Type
Indicates request or response input packet. 
Possible values = HTTP_REQ, HTTP_RES, TEXT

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

### -Input
Text representation of input packet.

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
Retrieve all policyevaluation object(s).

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
File Name : Invoke-ADCGetPolicyevaluation
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/policy/policyevaluation/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

