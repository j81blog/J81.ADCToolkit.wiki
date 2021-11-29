# Invoke-ADCUpdateAuditsyslogparams

## SYNOPSIS
Update Audit configuration Object.

## SYNTAX

```
Invoke-ADCUpdateAuditsyslogparams [[-Serverip] <String>] [[-Serverport] <Int32>] [[-Dateformat] <String>]
 [[-Loglevel] <String[]>] [[-Logfacility] <String>] [[-Tcp] <String>] [[-Acl] <String>] [[-Timezone] <String>]
 [[-Userdefinedauditlog] <String>] [[-Appflowexport] <String>] [[-Lsn] <String>] [[-Alg] <String>]
 [[-Subscriberlog] <String>] [[-Dns] <String>] [[-Sslinterception] <String>] [[-Urlfiltering] <String>]
 [[-Contentinspectionlog] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for system log parameters resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateAuditsyslogparams
```

An example how to update auditsyslogparams configuration Object(s).

## PARAMETERS

### -Serverip
IP address of the syslog server.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Serverport
Port on which the syslog server accepts connections.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dateformat
Format of dates in the logs. 
Supported formats are: 
* MMDDYYYY - U.S.
style month/date/year format. 
* DDMMYYYY.
European style -date/month/year format. 
* YYYYMMDD - ISO style year/month/date format. 
Possible values = MMDDYYYY, DDMMYYYY, YYYYMMDD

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

### -Loglevel
Types of information to be logged. 
Available settings function as follows: 
* ALL - All events. 
* EMERGENCY - Events that indicate an immediate crisis on the server. 
* ALERT - Events that might require action. 
* CRITICAL - Events that indicate an imminent server crisis. 
* ERROR - Events that indicate some type of error. 
* WARNING - Events that require action in the near future. 
* NOTICE - Events that the administrator should know about. 
* INFORMATIONAL - All but low-level events. 
* DEBUG - All events, in extreme detail. 
* NONE - No events. 
Possible values = ALL, EMERGENCY, ALERT, CRITICAL, ERROR, WARNING, NOTICE, INFORMATIONAL, DEBUG, NONE

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Logfacility
Facility value, as defined in RFC 3164, assigned to the log message. 
Log facility values are numbers 0 to 7 (LOCAL0 through LOCAL7).
Each number indicates where a specific message originated from, such as the Citrix ADC itself, the VPN, or external. 
Possible values = LOCAL0, LOCAL1, LOCAL2, LOCAL3, LOCAL4, LOCAL5, LOCAL6, LOCAL7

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

### -Tcp
Log TCP messages. 
Possible values = NONE, ALL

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

### -Acl
Log access control list (ACL) messages. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Timezone
Time zone used for date and timestamps in the logs. 
Available settings function as follows: 
* GMT_TIME - Coordinated Universal Time. 
* LOCAL_TIME Use the server's timezone setting. 
Possible values = GMT_TIME, LOCAL_TIME

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Userdefinedauditlog
Log user-configurable log messages to syslog. 
Setting this parameter to NO causes audit to ignore all user-configured message actions.
Setting this parameter to YES causes audit to log user-configured message actions that meet the other logging criteria. 
Possible values = YES, NO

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

### -Appflowexport
Export log messages to AppFlow collectors. 
Appflow collectors are entities to which log messages can be sent so that some action can be performed on them. 
Possible values = ENABLED, DISABLED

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

### -Lsn
Log the LSN messages. 
Possible values = ENABLED, DISABLED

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

### -Alg
Log the ALG messages. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Subscriberlog
Log subscriber session event information. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Dns
Log DNS related syslog messages. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sslinterception
Log SSL Interceptionn event information. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Urlfiltering
Log URL filtering event information. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Contentinspectionlog
Log Content Inspection event ifnormation. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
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
File Name : Invoke-ADCUpdateAuditsyslogparams
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/audit/auditsyslogparams/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

