# Invoke-ADCUnsetAaaldapparams

## SYNOPSIS
Unset AAA configuration Object.

## SYNTAX

```
Invoke-ADCUnsetAaaldapparams [[-serverip] <Boolean>] [[-serverport] <Boolean>] [[-authtimeout] <Boolean>]
 [[-ldapbase] <Boolean>] [[-ldapbinddn] <Boolean>] [[-ldapbinddnpassword] <Boolean>]
 [[-ldaploginname] <Boolean>] [[-searchfilter] <Boolean>] [[-groupattrname] <Boolean>]
 [[-subattributename] <Boolean>] [[-sectype] <Boolean>] [[-svrtype] <Boolean>] [[-ssonameattribute] <Boolean>]
 [[-passwdchange] <Boolean>] [[-nestedgroupextraction] <Boolean>] [[-maxnestinglevel] <Boolean>]
 [[-groupnameidentifier] <Boolean>] [[-groupsearchattribute] <Boolean>] [[-groupsearchsubattribute] <Boolean>]
 [[-groupsearchfilter] <Boolean>] [[-defaultauthenticationgroup] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for LDAP parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetAaaldapparams
```

An example how to unset aaaldapparams configuration Object(s).

## PARAMETERS

### -serverip
IP address of your LDAP server.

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

### -serverport
Port number on which the LDAP server listens for connections.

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

### -authtimeout
Maximum number of seconds that the Citrix ADC waits for a response from the LDAP server.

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

### -ldapbase
Base (the server and location) from which LDAP search commands should start. 
If the LDAP server is running locally, the default value of base is dc=netscaler, dc=com.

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

### -ldapbinddn
Complete distinguished name (DN) string used for binding to the LDAP server.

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

### -ldapbinddnpassword
Password for binding to the LDAP server.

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

### -ldaploginname
Name attribute that the Citrix ADC uses to query the external LDAP server or an Active Directory.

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

### -searchfilter
String to be combined with the default LDAP user search string to form the value to use when executing an LDAP search. 
For example, the following values: 
vpnallowed=true, 
ldaploginame=""samaccount"" 
when combined with the user-supplied username ""bob"", yield the following LDAP search string: 
""(;(vpnallowed=true)(samaccount=bob)"".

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

### -groupattrname
Attribute name used for group extraction from the LDAP server.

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

### -subattributename
Subattribute name used for group extraction from the LDAP server.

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

### -sectype
Type of security used for communications between the Citrix ADC and the LDAP server.
For the PLAINTEXT setting, no encryption is required. 
Possible values = PLAINTEXT, TLS, SSL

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

### -svrtype
The type of LDAP server. 
Possible values = AD, NDS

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

### -ssonameattribute
Attribute used by the Citrix ADC to query an external LDAP server or Active Directory for an alternative username. 
This alternative username is then used for single sign-on (SSO).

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

### -passwdchange
Accept password change requests. 
Possible values = ENABLED, DISABLED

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

### -nestedgroupextraction
Queries the external LDAP server to determine whether the specified group belongs to another group. 
Possible values = ON, OFF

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

### -maxnestinglevel
Number of levels up to which the system can query nested LDAP groups.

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

### -groupnameidentifier
LDAP-group attribute that uniquely identifies the group.
No two groups on one LDAP server can have the same group name identifier.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -groupsearchattribute
LDAP-group attribute that designates the parent group of the specified group.
Use this attribute to search for a group's parent group.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -groupsearchsubattribute
LDAP-group subattribute that designates the parent group of the specified group.
Use this attribute to search for a group's parent group.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -groupsearchfilter
Search-expression that can be specified for sending group-search requests to the LDAP server.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -defaultauthenticationgroup
This is the default group that is chosen when the authentication succeeds in addition to extracted groups.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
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
File Name : Invoke-ADCUnsetAaaldapparams
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/aaa/aaaldapparams
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

