---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCAddDnskey

## SYNOPSIS
Add Domain Name Service configuration Object.

## SYNTAX

```
Invoke-ADCAddDnskey [-Keyname] <String> [-Publickey] <String> [-Privatekey] <String> [[-Expires] <Double>]
 [[-Units1] <String>] [[-Notificationperiod] <Double>] [[-Units2] <String>] [[-Ttl] <Double>]
 [[-Password] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for dns key resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddDnskey -keyname <string> -publickey <string> -privatekey <string>
```

An example how to add dnskey configuration Object(s).

## PARAMETERS

### -Keyname
Name of the public-private key pair to publish in the zone.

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

### -Publickey
File name of the public key.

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

### -Privatekey
File name of the private key.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Expires
Time period for which to consider the key valid, after the key is used to sign a zone.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 120
Accept pipeline input: False
Accept wildcard characters: False
```

### -Units1
Units for the expiry period. 
Possible values = MINUTES, HOURS, DAYS

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: DAYS
Accept pipeline input: False
Accept wildcard characters: False
```

### -Notificationperiod
Time at which to generate notification of key expiration, specified as number of days, hours, or minutes before expiry.
Must be less than the expiry period.
The notification is an SNMP trap sent to an SNMP manager.
To enable the appliance to send the trap, enable the DNSKEY-EXPIRY SNMP alarm.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 7
Accept pipeline input: False
Accept wildcard characters: False
```

### -Units2
Units for the notification period. 
Possible values = MINUTES, HOURS, DAYS

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: DAYS
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ttl
Time to Live (TTL), in seconds, for the DNSKEY resource record created in the zone.
TTL is the time for which the record must be cached by the DNS proxies.
If the TTL is not specified, either the DNS zone's minimum TTL or the default value of 3600 is used.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: 3600
Accept pipeline input: False
Accept wildcard characters: False
```

### -Password
Passphrase for reading the encrypted public/private DNS keys.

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
Return details about the created dnskey item.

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
File Name : Invoke-ADCAddDnskey
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/dns/dnskey/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

