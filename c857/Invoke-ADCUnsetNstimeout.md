# Invoke-ADCUnsetNstimeout

## SYNOPSIS
Unset NS configuration Object.

## SYNTAX

```
Invoke-ADCUnsetNstimeout [[-zombie] <Boolean>] [[-client] <Boolean>] [[-server] <Boolean>]
 [[-httpclient] <Boolean>] [[-httpserver] <Boolean>] [[-tcpclient] <Boolean>] [[-tcpserver] <Boolean>]
 [[-anyclient] <Boolean>] [[-anyserver] <Boolean>] [[-anytcpclient] <Boolean>] [[-anytcpserver] <Boolean>]
 [[-halfclose] <Boolean>] [[-nontcpzombie] <Boolean>] [[-reducedfintimeout] <Boolean>]
 [[-reducedrsttimeout] <Boolean>] [[-newconnidletimeout] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for timeout resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetNstimeout
```

An example how to unset nstimeout configuration Object(s).

## PARAMETERS

### -zombie
Interval, in seconds, at which the Citrix ADC zombie cleanup process must run.
This process cleans up inactive TCP connections.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -client
Client idle timeout (in seconds).
If zero, the service-type default value is taken when service is created.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -server
Server idle timeout (in seconds).
If zero, the service-type default value is taken when service is created.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -httpclient
Global idle timeout, in seconds, for client connections of HTTP service type.
This value is over ridden by the client timeout that is configured on individual entities.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -httpserver
Global idle timeout, in seconds, for server connections of HTTP service type.
This value is over ridden by the server timeout that is configured on individual entities.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tcpclient
Global idle timeout, in seconds, for non-HTTP client connections of TCP service type.
This value is over ridden by the client timeout that is configured on individual entities.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -tcpserver
Global idle timeout, in seconds, for non-HTTP server connections of TCP service type.
This value is over ridden by the server timeout that is configured on entities.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -anyclient
Global idle timeout, in seconds, for non-TCP client connections.
This value is over ridden by the client timeout that is configured on individual entities.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -anyserver
Global idle timeout, in seconds, for non TCP server connections.
This value is over ridden by the server timeout that is configured on individual entities.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -anytcpclient
Global idle timeout, in seconds, for TCP client connections.
This value takes precedence over entity level timeout settings (vserver/service).
This is applicable only to transport protocol TCP.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -anytcpserver
Global idle timeout, in seconds, for TCP server connections.
This value takes precedence over entity level timeout settings ( vserver/service).
This is applicable only to transport protocol TCP.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -halfclose
Idle timeout, in seconds, for connections that are in TCP half-closed state.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -nontcpzombie
Interval at which the zombie clean-up process for non-TCP connections should run.
Inactive IP NAT connections will be cleaned up.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -reducedfintimeout
Alternative idle timeout, in seconds, for closed TCP NATPCB connections.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -reducedrsttimeout
Timer interval, in seconds, for abruptly terminated TCP NATPCB connections.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -newconnidletimeout
Timer interval, in seconds, for new TCP NATPCB connections on which no data was received.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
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
File Name : Invoke-ADCUnsetNstimeout
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nstimeout
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

