# Invoke-ADCUpdateNstimeout

## SYNOPSIS
Update NS configuration Object.

## SYNTAX

```
Invoke-ADCUpdateNstimeout [[-Zombie] <Double>] [[-Client] <Double>] [[-Server] <Double>]
 [[-Httpclient] <Double>] [[-Httpserver] <Double>] [[-Tcpclient] <Double>] [[-Tcpserver] <Double>]
 [[-Anyclient] <Double>] [[-Anyserver] <Double>] [[-Anytcpclient] <Double>] [[-Anytcpserver] <Double>]
 [[-Halfclose] <Double>] [[-Nontcpzombie] <Double>] [[-Reducedfintimeout] <Double>]
 [[-Reducedrsttimeout] <Double>] [[-Newconnidletimeout] <Double>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for timeout resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateNstimeout
```

An example how to update nstimeout configuration Object(s).

## PARAMETERS

### -Zombie
Interval, in seconds, at which the Citrix ADC zombie cleanup process must run.
This process cleans up inactive TCP connections.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Client
Client idle timeout (in seconds).
If zero, the service-type default value is taken when service is created.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Server
Server idle timeout (in seconds).
If zero, the service-type default value is taken when service is created.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Httpclient
Global idle timeout, in seconds, for client connections of HTTP service type.
This value is over ridden by the client timeout that is configured on individual entities.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Httpserver
Global idle timeout, in seconds, for server connections of HTTP service type.
This value is over ridden by the server timeout that is configured on individual entities.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tcpclient
Global idle timeout, in seconds, for non-HTTP client connections of TCP service type.
This value is over ridden by the client timeout that is configured on individual entities.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tcpserver
Global idle timeout, in seconds, for non-HTTP server connections of TCP service type.
This value is over ridden by the server timeout that is configured on entities.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Anyclient
Global idle timeout, in seconds, for non-TCP client connections.
This value is over ridden by the client timeout that is configured on individual entities.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Anyserver
Global idle timeout, in seconds, for non TCP server connections.
This value is over ridden by the server timeout that is configured on individual entities.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Anytcpclient
Global idle timeout, in seconds, for TCP client connections.
This value takes precedence over entity level timeout settings (vserver/service).
This is applicable only to transport protocol TCP.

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

### -Anytcpserver
Global idle timeout, in seconds, for TCP server connections.
This value takes precedence over entity level timeout settings ( vserver/service).
This is applicable only to transport protocol TCP.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Halfclose
Idle timeout, in seconds, for connections that are in TCP half-closed state.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Nontcpzombie
Interval at which the zombie clean-up process for non-TCP connections should run.
Inactive IP NAT connections will be cleaned up.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Reducedfintimeout
Alternative idle timeout, in seconds, for closed TCP NATPCB connections.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Reducedrsttimeout
Timer interval, in seconds, for abruptly terminated TCP NATPCB connections.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Newconnidletimeout
Timer interval, in seconds, for new TCP NATPCB connections on which no data was received.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: 0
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
File Name : Invoke-ADCUpdateNstimeout
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nstimeout/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

