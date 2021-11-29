# Invoke-ADCAddVpnintranetapplication

## SYNOPSIS
Add SSL VPN configuration Object.

## SYNTAX

```
Invoke-ADCAddVpnintranetapplication [-Intranetapplication] <String> [[-Protocol] <String>] [[-Destip] <String>]
 [[-Netmask] <String>] [[-Iprange] <String>] [[-Hostname] <String>] [[-Clientapplication] <String[]>]
 [[-Spoofiip] <String>] [[-Destport] <String>] [[-Interception] <String>] [[-Srcip] <String>]
 [[-Srcport] <Int32>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for SSLVPN intranet application resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddVpnintranetapplication -intranetapplication <string>
```

An example how to add vpnintranetapplication configuration Object(s).

## PARAMETERS

### -Intranetapplication
Name of the intranet application.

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

### -Protocol
Protocol used by the intranet application.
If protocol is set to BOTH, TCP and UDP traffic is allowed. 
Possible values = TCP, UDP, ANY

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

### -Destip
Destination IP address, IP range, or host name of the intranet application.
This address is the server IP address.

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

### -Netmask
Destination subnet mask for the intranet application.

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

### -Iprange
If you have multiple servers in your network, such as web, email, and file shares, configure an intranet application that includes the IP range for all the network applications.
This allows users to access all the intranet applications contained in the IP address range.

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

### -Hostname
Name of the host for which to configure interception.
The names are resolved during interception when users log on with the Citrix Gateway Plug-in.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clientapplication
Names of the client applications, such as PuTTY and Xshell.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Spoofiip
IP address that the intranet application will use to route the connection through the virtual adapter. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: ON
Accept pipeline input: False
Accept wildcard characters: False
```

### -Destport
Destination TCP or UDP port number for the intranet application.
Use a hyphen to specify a range of port numbers, for example 90-95.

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

### -Interception
Interception mode for the intranet application or resource.
Correct value depends on the type of client software used to make connections.
If the interception mode is set to TRANSPARENT, users connect with the Citrix Gateway Plug-in for Windows.
With the PROXY setting, users connect with the Citrix Gateway Plug-in for Java. 
Possible values = PROXY, TRANSPARENT

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Srcip
Source IP address.
Required if interception mode is set to PROXY.
Default is the loopback address, 127.0.0.1.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Srcport
Source port for the application for which the Citrix Gateway virtual server proxies the traffic.
If users are connecting from a device that uses the Citrix Gateway Plug-in for Java, applications must be configured manually by using the source IP address and TCP port values specified in the intranet application profile.
If a port value is not set, the destination port value is used.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created vpnintranetapplication item.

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
File Name : Invoke-ADCAddVpnintranetapplication
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/vpn/vpnintranetapplication/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

