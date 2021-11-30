# Invoke-ADCAddContentinspectioncallout

## SYNOPSIS
Add CI configuration Object.

## SYNTAX

```
Invoke-ADCAddContentinspectioncallout [-Name] <String> [-Type] <String> [[-Profilename] <String>]
 [[-Servername] <String>] [[-Serverip] <String>] [[-Serverport] <Double>] [-Returntype] <String>
 [-Resultexpr] <String> [[-Comment] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Content Inspection callout resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddContentinspectioncallout -name <string> -type <string> -returntype <string> -resultexpr <string>
```

An example how to add contentinspectioncallout configuration Object(s).

## PARAMETERS

### -Name
Name for the Content Inspection callout.
Not case sensitive.
Must begin with an ASCII letter or underscore (_) character, and must consist only of ASCII alphanumeric or underscore characters.
Must not begin with 're' or 'xp' or be a word reserved for use as an expression qualifier prefix (such as HTTP) or enumeration value (such as ASCII).
Must not be the name of an existing named expression, pattern set, dataset, stringmap, or callout.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Type
Type of the Content Inspection callout.
It must be one of the following: 
* ICAP - Sends ICAP request to the configured ICAP server. 
Possible values = ICAP

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Profilename
Name of the Content Inspection profile.
The type of the configured profile must match the type specified using -type argument.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Servername
Name of the load balancing or content switching virtual server or service to which the Content Inspection request is issued.
Mutually exclusive with server IP address and port parameters.
The service type must be TCP or SSL_TCP.
If there are vservers and services with the same name, then vserver is selected.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Serverip
IP address of Content Inspection server.
Mutually exclusive with the server name parameter.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Serverport
Port of the Content Inspection server.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 1344
Accept pipeline input: False
Accept wildcard characters: False
```

### -Returntype
Type of data that the target callout agent returns in response to the callout. 
Available settings function as follows: 
* TEXT - Treat the returned value as a text string. 
* NUM - Treat the returned value as a number. 
* BOOL - Treat the returned value as a Boolean value. 
Note: You cannot change the return type after it is set. 
Possible values = BOOL, NUM, TEXT

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Resultexpr
Expression that extracts the callout results from the response sent by the CI callout agent.
Must be a response based expression, that is, it must begin with ICAP.RES.
The operations in this expression must match the return type.
For example, if you configure a return type of TEXT, the result expression must be a text based expression, as in the following example: icap.res.header("ISTag").

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Comment
Any comments to preserve information about this Content Inspection callout.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created contentinspectioncallout item.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCAddContentinspectioncallout
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/contentinspection/contentinspectioncallout/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

