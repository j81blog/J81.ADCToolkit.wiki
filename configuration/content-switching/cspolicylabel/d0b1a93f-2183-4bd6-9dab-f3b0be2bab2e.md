# Invoke-ADCAddCspolicylabel

## SYNOPSIS
Add Content Switching configuration Object.

## SYNTAX

```
Invoke-ADCAddCspolicylabel [-Labelname] <String> [-Cspolicylabeltype] <String> [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for CS policy label resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddCspolicylabel -labelname <string> -cspolicylabeltype <string>
```

An example how to add cspolicylabel configuration Object(s).

## PARAMETERS

### -Labelname
Name for the policy label.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at sign (@), equal sign (=), and hyphen (-) characters. 
The label name must be unique within the list of policy labels for content switching.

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

### -Cspolicylabeltype
Protocol supported by the policy label.
All policies bound to the policy label must either match the specified protocol or be a subtype of that protocol.
Available settings function as follows: 
* HTTP - Supports policies that process HTTP traffic.
Used to access unencrypted Web sites.
(The default.) 
* SSL - Supports policies that process HTTPS/SSL encrypted traffic.
Used to access encrypted Web sites. 
* TCP - Supports policies that process any type of TCP traffic, including HTTP. 
* SSL_TCP - Supports policies that process SSL-encrypted TCP traffic, including SSL. 
* UDP - Supports policies that process any type of UDP-based traffic, including DNS. 
* DNS - Supports policies that process DNS traffic. 
* ANY - Supports all types of policies except HTTP, SSL, and TCP. 
* SIP_UDP - Supports policies that process UDP based Session Initiation Protocol (SIP) traffic.
SIP initiates, manages, and terminates multimedia communications sessions, and has emerged as the standard for Internet telephony (VoIP). 
* RTSP - Supports policies that process Real Time Streaming Protocol (RTSP) traffic.
RTSP provides delivery of multimedia and other streaming data, such as audio, video, and other types of streamed media. 
* RADIUS - Supports policies that process Remote Authentication Dial In User Service (RADIUS) traffic.
RADIUS supports combined authentication, authorization, and auditing services for network management. 
* MYSQL - Supports policies that process MYSQL traffic. 
* MSSQL - Supports policies that process Microsoft SQL traffic. 
Possible values = HTTP, TCP, RTSP, SSL, SSL_TCP, UDP, DNS, SIP_UDP, SIP_TCP, ANY, RADIUS, RDP, MYSQL, MSSQL, ORACLE, DIAMETER, SSL_DIAMETER, FTP, DNS_TCP, SMPP, MQTT, MQTT_TLS, HTTP_QUIC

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

### -PassThru
Return details about the created cspolicylabel item.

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
File Name : Invoke-ADCAddCspolicylabel
Version   : v2111.2111
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cs/cspolicylabel/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

