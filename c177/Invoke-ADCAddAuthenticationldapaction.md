# Invoke-ADCAddAuthenticationldapaction

## SYNOPSIS
Add Authentication configuration Object.

## SYNTAX

```
Invoke-ADCAddAuthenticationldapaction [-Name] <String> [[-Serverip] <String>] [[-Servername] <String>]
 [[-Serverport] <Int32>] [[-Authtimeout] <Double>] [[-Ldapbase] <String>] [[-Ldapbinddn] <String>]
 [[-Ldapbinddnpassword] <String>] [[-Ldaploginname] <String>] [[-Searchfilter] <String>]
 [[-Groupattrname] <String>] [[-Subattributename] <String>] [[-Sectype] <String>] [[-Svrtype] <String>]
 [[-Ssonameattribute] <String>] [[-Authentication] <String>] [[-Requireuser] <String>]
 [[-Passwdchange] <String>] [[-Nestedgroupextraction] <String>] [[-Maxnestinglevel] <Double>]
 [[-Followreferrals] <String>] [[-Maxldapreferrals] <Double>] [[-Referraldnslookup] <String>]
 [[-Mssrvrecordlocation] <String>] [[-Validateservercert] <String>] [[-Ldaphostname] <String>]
 [[-Groupnameidentifier] <String>] [[-Groupsearchattribute] <String>] [[-Groupsearchsubattribute] <String>]
 [[-Groupsearchfilter] <String>] [[-Defaultauthenticationgroup] <String>] [[-Attribute1] <String>]
 [[-Attribute2] <String>] [[-Attribute3] <String>] [[-Attribute4] <String>] [[-Attribute5] <String>]
 [[-Attribute6] <String>] [[-Attribute7] <String>] [[-Attribute8] <String>] [[-Attribute9] <String>]
 [[-Attribute10] <String>] [[-Attribute11] <String>] [[-Attribute12] <String>] [[-Attribute13] <String>]
 [[-Attribute14] <String>] [[-Attribute15] <String>] [[-Attribute16] <String>] [[-Attributes] <String>]
 [[-Sshpublickey] <String>] [[-Pushservice] <String>] [[-Otpsecret] <String>] [[-Email] <String>]
 [[-Kbattribute] <String>] [[-Alternateemailattr] <String>] [[-Cloudattributes] <String>] [-PassThru] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for LDAP action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddAuthenticationldapaction -name <string>
```

An example how to add authenticationldapaction configuration Object(s).

## PARAMETERS

### -Name
Name for the new LDAP action. 
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.) pound (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after the LDAP action is added.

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

### -Serverip
IP address assigned to the LDAP server.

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

### -Servername
LDAP server name as a FQDN.
Mutually exclusive with LDAP IP address.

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

### -Serverport
Port on which the LDAP server accepts connections.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 389
Accept pipeline input: False
Accept wildcard characters: False
```

### -Authtimeout
Number of seconds the Citrix ADC waits for a response from the RADIUS server.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 3
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ldapbase
Base (node) from which to start LDAP searches. 
If the LDAP server is running locally, the default value of base is dc=netscaler, dc=com.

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

### -Ldapbinddn
Full distinguished name (DN) that is used to bind to the LDAP server. 
Default: cn=Manager,dc=netscaler,dc=com.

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

### -Ldapbinddnpassword
Password used to bind to the LDAP server.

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

### -Ldaploginname
LDAP login name attribute. 
The Citrix ADC uses the LDAP login name to query external LDAP servers or Active Directories.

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

### -Searchfilter
String to be combined with the default LDAP user search string to form the search value.
For example, if the search filter "vpnallowed=true" is combined with the LDAP login name "samaccount" and the user-supplied username is "bob", the result is the LDAP search string ""(;(vpnallowed=true)(samaccount=bob)"" (Be sure to enclose the search string in two sets of double quotation marks; both sets are needed.).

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

### -Groupattrname
LDAP group attribute name. 
Used for group extraction on the LDAP server.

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

### -Subattributename
LDAP group sub-attribute name. 
Used for group extraction from the LDAP server.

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

### -Sectype
Type of security used for communications between the Citrix ADC and the LDAP server.
For the PLAINTEXT setting, no encryption is required. 
Possible values = PLAINTEXT, TLS, SSL

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: PLAINTEXT
Accept pipeline input: False
Accept wildcard characters: False
```

### -Svrtype
The type of LDAP server. 
Possible values = AD, NDS

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: AAA_LDAP_SERVER_TYPE_DEFAULT
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ssonameattribute
LDAP single signon (SSO) attribute. 
The Citrix ADC uses the SSO name attribute to query external LDAP servers or Active Directories for an alternate username.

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

### -Authentication
Perform LDAP authentication. 
If authentication is disabled, any LDAP authentication attempt returns authentication success if the user is found. 
CAUTION!
Authentication should be disabled only for authorization group extraction or where other (non-LDAP) authentication methods are in use and either bound to a primary list or flagged as secondary. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Requireuser
Require a successful user search for authentication. 
CAUTION!
This field should be set to NO only if usersearch not required \[Both username validation as well as password validation skipped\] and (non-LDAP) authentication methods are in use and either bound to a primary list or flagged as secondary. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: YES
Accept pipeline input: False
Accept wildcard characters: False
```

### -Passwdchange
Allow password change requests. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Nestedgroupextraction
Allow nested group extraction, in which the Citrix ADC queries external LDAP servers to determine whether a group is part of another group. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Maxnestinglevel
If nested group extraction is ON, specifies the number of levels up to which group extraction is performed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: 2
Accept pipeline input: False
Accept wildcard characters: False
```

### -Followreferrals
Setting this option to ON enables following LDAP referrals received from the LDAP server. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Maxldapreferrals
Specifies the maximum number of nested referrals to follow.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: 1
Accept pipeline input: False
Accept wildcard characters: False
```

### -Referraldnslookup
Specifies the DNS Record lookup Type for the referrals. 
Possible values = A-REC, SRV-REC, MSSRV-REC

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: A-REC
Accept pipeline input: False
Accept wildcard characters: False
```

### -Mssrvrecordlocation
MSSRV Specific parameter.
Used to locate the DNS node to which the SRV record pertains in the domainname.
The domainname is appended to it to form the srv record. 
Example : For "dc._msdcs", the srv record formed is _ldap._tcp.dc._msdcs.\<domainname\>.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Validateservercert
When to validate LDAP server certs. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ldaphostname
Hostname for the LDAP server.
If -validateServerCert is ON then this must be the host name on the certificate from the LDAP server. 
A hostname mismatch will cause a connection failure.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 27
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Groupnameidentifier
Name that uniquely identifies a group in LDAP or Active Directory.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 28
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Groupsearchattribute
LDAP group search attribute. 
Used to determine to which groups a group belongs.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 29
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Groupsearchsubattribute
LDAP group search subattribute. 
Used to determine to which groups a group belongs.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 30
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Groupsearchfilter
String to be combined with the default LDAP group search string to form the search value.
For example, the group search filter ""vpnallowed=true"" when combined with the group identifier ""samaccount"" and the group name ""g1"" yields the LDAP search string ""(;(vpnallowed=true)(samaccount=g1)"".
If nestedGroupExtraction is ENABLED, the filter is applied on the first level group search as well, otherwise first level groups (of which user is a direct member of) will be fetched without applying this filter.
(Be sure to enclose the search string in two sets of double quotation marks; both sets are needed.).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Defaultauthenticationgroup
This is the default group that is chosen when the authentication succeeds in addition to extracted groups.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute1
Expression that would be evaluated to extract attribute1 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 33
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute2
Expression that would be evaluated to extract attribute2 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 34
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute3
Expression that would be evaluated to extract attribute3 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 35
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute4
Expression that would be evaluated to extract attribute4 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 36
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute5
Expression that would be evaluated to extract attribute5 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 37
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute6
Expression that would be evaluated to extract attribute6 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 38
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute7
Expression that would be evaluated to extract attribute7 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 39
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute8
Expression that would be evaluated to extract attribute8 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 40
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute9
Expression that would be evaluated to extract attribute9 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 41
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute10
Expression that would be evaluated to extract attribute10 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 42
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute11
Expression that would be evaluated to extract attribute11 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 43
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute12
Expression that would be evaluated to extract attribute12 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 44
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute13
Expression that would be evaluated to extract attribute13 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 45
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute14
Expression that would be evaluated to extract attribute14 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 46
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute15
Expression that would be evaluated to extract attribute15 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 47
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attribute16
Expression that would be evaluated to extract attribute16 from the ldap response.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 48
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Attributes
List of attribute names separated by ',' which needs to be fetched from ldap server. 
Note that preceeding and trailing spaces will be removed. 
Attribute name can be 127 bytes and total length of this string should not cross 2047 bytes. 
These attributes have multi-value support separated by ',' and stored as key-value pair in AAA session.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 49
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sshpublickey
SSH PublicKey is attribute on AD.
This attribute is used to retrieve ssh PublicKey for RBA authentication.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 50
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Pushservice
Name of the service used to send push notifications.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 51
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Otpsecret
OneTimePassword(OTP) Secret key attribute on AD.
This attribute is used to store and retrieve secret key used for OTP check.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 52
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Email
The Citrix ADC uses the email attribute to query the Active Directory for the email id of a user.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 53
Default value: Mail
Accept pipeline input: False
Accept wildcard characters: False
```

### -Kbattribute
KnowledgeBasedAuthentication(KBA) attribute on AD.
This attribute is used to store and retrieve preconfigured Question and Answer knowledge base used for KBA authentication.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 54
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Alternateemailattr
The NetScaler appliance uses the alternateive email attribute to query the Active Directory for the alternative email id of a user.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 55
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cloudattributes
The Citrix ADC uses the cloud attributes to extract additional attributes from LDAP servers required for Citrix Cloud operations. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 56
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created authenticationldapaction item.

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
File Name : Invoke-ADCAddAuthenticationldapaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationldapaction/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

