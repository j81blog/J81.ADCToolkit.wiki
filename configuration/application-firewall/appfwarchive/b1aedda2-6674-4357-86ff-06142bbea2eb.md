# Invoke-ADCImportAppfwarchive

## SYNOPSIS
Import Application Firewall configuration Object.

## SYNTAX

```
Invoke-ADCImportAppfwarchive [-Src] <String> [-Name] <String> [[-Comment] <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for archive resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCImportAppfwarchive -src <string> -name <string>
```

An example how to import appfwarchive configuration Object(s).

## PARAMETERS

### -Src
Indicates the source of the tar archive file as a URL 
of the form 
\<protocol\>://\<host\>\[:\<port\>\]\[/\<path\>\] 
\<protocol\> is http or https. 
\<host\> is the DNS name or IP address of the http or https server. 
\<port\> is the port number of the server.
If omitted, the 
default port for http or https will be used. 
\<path\> is the path of the file on the server. 
Import will fail if an https server requires client 
certificate authentication. 
.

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

### -Name
Name of tar archive.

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

### -Comment
Comments associated with this archive.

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
File Name : Invoke-ADCImportAppfwarchive
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appfw/appfwarchive/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

