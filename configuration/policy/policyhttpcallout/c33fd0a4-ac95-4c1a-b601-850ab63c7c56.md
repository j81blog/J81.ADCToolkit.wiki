# Invoke-ADCUnsetPolicyhttpcallout

## SYNOPSIS
Unset Policy configuration Object.

## SYNTAX

```
Invoke-ADCUnsetPolicyhttpcallout [[-Name] <String>] [[-ipaddress] <Boolean>] [[-port] <Boolean>]
 [[-vserver] <Boolean>] [[-httpmethod] <Boolean>] [[-hostexpr] <Boolean>] [[-urlstemexpr] <Boolean>]
 [[-headers] <Boolean>] [[-parameters] <Boolean>] [[-bodyexpr] <Boolean>] [[-fullreqexpr] <Boolean>]
 [[-resultexpr] <Boolean>] [[-cacheforsecs] <Boolean>] [[-comment] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for HTTP callout resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetPolicyhttpcallout -name <string>
```

An example how to unset policyhttpcallout configuration Object(s).

## PARAMETERS

### -Name
Name for the HTTP callout.
Not case sensitive.
Must begin with an ASCII letter or underscore (_) character, and must consist only of ASCII alphanumeric or underscore characters.
Must not begin with 're' or 'xp' or be a word reserved for use as an expression qualifier prefix (such as HTTP) or enumeration value (such as ASCII).
Must not be the name of an existing named expression, pattern set, dataset, stringmap, or HTTP callout.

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

### -ipaddress
IP Address of the server (callout agent) to which the callout is sent.
Can be an IPv4 or IPv6 address. 
Mutually exclusive with the Virtual Server parameter.
Therefore, you cannot set the \<IP Address, Port\> and the Virtual Server in the same HTTP callout.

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

### -port
Server port to which the HTTP callout agent is mapped.
Mutually exclusive with the Virtual Server parameter.
Therefore, you cannot set the \<IP Address, Port\> and the Virtual Server in the same HTTP callout.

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

### -vserver
Name of the load balancing, content switching, or cache redirection virtual server (the callout agent) to which the HTTP callout is sent.
The service type of the virtual server must be HTTP.
Mutually exclusive with the IP address and port parameters.
Therefore, you cannot set the \<IP Address, Port\> and the Virtual Server in the same HTTP callout.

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

### -httpmethod
Method used in the HTTP request that this callout sends.
Mutually exclusive with the full HTTP request expression. 
Possible values = GET, POST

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

### -hostexpr
String expression to configure the Host header.
Can contain a literal value (for example, 10.101.10.11) or a derived value (for example, http.req.header("Host")).
The literal value can be an IP address or a fully qualified domain name.
Mutually exclusive with the full HTTP request expression.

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

### -urlstemexpr
String expression for generating the URL stem.
Can contain a literal string (for example, "/mysite/index.html") or an expression that derives the value (for example, http.req.url).
Mutually exclusive with the full HTTP request expression.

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

### -headers
One or more headers to insert into the HTTP request.
Each header is specified as "name(expr)", where expr is an expression that is evaluated at runtime to provide the value for the named header.
You can configure a maximum of eight headers for an HTTP callout.
Mutually exclusive with the full HTTP request expression.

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

### -parameters
One or more query parameters to insert into the HTTP request URL (for a GET request) or into the request body (for a POST request).
Each parameter is specified as "name(expr)", where expr is an expression that is evaluated at run time to provide the value for the named parameter (name=value).
The parameter values are URL encoded.
Mutually exclusive with the full HTTP request expression.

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

### -bodyexpr
An advanced string expression for generating the body of the request.
The expression can contain a literal string or an expression that derives the value (for example, client.ip.src).
Mutually exclusive with -fullReqExpr.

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

### -fullreqexpr
Exact HTTP request, in the form of an expression, which the Citrix ADC sends to the callout agent.
If you set this parameter, you must not include HTTP method, host expression, URL stem expression, headers, or parameters. 
The request expression is constrained by the feature for which the callout is used.
For example, an HTTP.RES expression cannot be used in a request-time policy bank or in a TCP content switching policy bank. 
The Citrix ADC does not check the validity of this request.
You must manually validate the request.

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

### -resultexpr
Expression that extracts the callout results from the response sent by the HTTP callout agent.
Must be a response based expression, that is, it must begin with HTTP.RES.
The operations in this expression must match the return type.
For example, if you configure a return type of TEXT, the result expression must be a text based expression.
If the return type is NUM, the result expression (resultExpr) must return a numeric value, as in the following example: http.res.body(10000).length.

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

### -cacheforsecs
Duration, in seconds, for which the callout response is cached.
The cached responses are stored in an integrated caching content group named "calloutContentGroup".
If no duration is configured, the callout responses will not be cached unless normal caching configuration is used to cache them.
This parameter takes precedence over any normal caching configuration that would otherwise apply to these responses. 
Note that the calloutContentGroup definition may not be modified or removed nor may it be used with other cache policies.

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

### -comment
Any comments to preserve information about this HTTP callout.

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
File Name : Invoke-ADCUnsetPolicyhttpcallout
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/policy/policyhttpcallout
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

