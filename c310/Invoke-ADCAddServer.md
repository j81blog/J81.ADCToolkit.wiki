# Invoke-ADCAddServer

## SYNOPSIS
Add Basic configuration Object.

## SYNTAX

```
Invoke-ADCAddServer [-Name] <String> [[-Ipaddress] <String>] [[-Domain] <String>] [[-Translationip] <String>]
 [[-Translationmask] <String>] [[-Domainresolveretry] <Int32>] [[-State] <String>] [[-Ipv6address] <String>]
 [[-Comment] <String>] [[-Td] <Double>] [[-Querytype] <String>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for server resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddServer -name <string>
```

An example how to add server configuration Object(s).

## PARAMETERS

### -Name
Name for the server. 
Must begin with an ASCII alphabetic or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters. 
Can be changed after the name is created.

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

### -Ipaddress
IPv4 or IPv6 address of the server.
If you create an IP address based server, you can specify the name of the server, instead of its IP address, when creating a service.
Note: If you do not create a server entry, the server IP address that you enter when you create a service becomes the name of the server.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Domain
Domain name of the server.
For a domain based configuration, you must create the server first.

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

### -Translationip
IP address used to transform the server's DNS-resolved IP address.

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

### -Translationmask
The netmask of the translation ip.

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

### -Domainresolveretry
Time, in seconds, for which the Citrix ADC must wait, after DNS resolution fails, before sending the next DNS query to resolve the domain name.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 5
Accept pipeline input: False
Accept wildcard characters: False
```

### -State
Initial state of the server. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ipv6address
Support IPv6 addressing mode.
If you configure a server with the IPv6 addressing mode, you cannot use the server in the IPv4 addressing mode. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Comment
Any information about the server.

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

### -Td
Integer value that uniquely identifies the traffic domain in which you want to configure the entity.
If you do not specify an ID, the entity becomes part of the default traffic domain, which has an ID of 0.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Querytype
Specify the type of DNS resolution to be done on the configured domain to get the backend services.
Valid query types are A, AAAA and SRV with A being the default querytype.
The type of DNS resolution done on the domains in SRV records is inherited from ipv6 argument. 
Possible values = A, AAAA, SRV

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: A
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created server item.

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
File Name : Invoke-ADCAddServer
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/basic/server/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

