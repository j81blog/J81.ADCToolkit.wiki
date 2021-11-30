# Invoke-ADCUnsetAuthenticationsamlaction

## SYNOPSIS
Unset Authentication configuration Object.

## SYNTAX

```
Invoke-ADCUnsetAuthenticationsamlaction [[-Name] <String>] [[-metadataurl] <Boolean>]
 [[-samlsigningcertname] <Boolean>] [[-samlredirecturl] <Boolean>] [[-samlacsindex] <Boolean>]
 [[-samluserfield] <Boolean>] [[-samlrejectunsignedassertion] <Boolean>] [[-samlissuername] <Boolean>]
 [[-samltwofactor] <Boolean>] [[-defaultauthenticationgroup] <Boolean>] [[-attribute1] <Boolean>]
 [[-attribute2] <Boolean>] [[-attribute3] <Boolean>] [[-attribute4] <Boolean>] [[-attribute5] <Boolean>]
 [[-attribute6] <Boolean>] [[-attribute7] <Boolean>] [[-attribute8] <Boolean>] [[-attribute9] <Boolean>]
 [[-attribute10] <Boolean>] [[-attribute11] <Boolean>] [[-attribute12] <Boolean>] [[-attribute13] <Boolean>]
 [[-attribute14] <Boolean>] [[-attribute15] <Boolean>] [[-attribute16] <Boolean>] [[-attributes] <Boolean>]
 [[-relaystaterule] <Boolean>] [[-signaturealg] <Boolean>] [[-digestmethod] <Boolean>]
 [[-requestedauthncontext] <Boolean>] [[-authnctxclassref] <Boolean>] [[-customauthnctxclassref] <Boolean>]
 [[-samlbinding] <Boolean>] [[-attributeconsumingserviceindex] <Boolean>] [[-sendthumbprint] <Boolean>]
 [[-enforceusername] <Boolean>] [[-logouturl] <Boolean>] [[-artifactresolutionserviceurl] <Boolean>]
 [[-skewtime] <Boolean>] [[-logoutbinding] <Boolean>] [[-forceauthn] <Boolean>] [[-groupnamefield] <Boolean>]
 [[-audience] <Boolean>] [[-metadatarefreshinterval] <Boolean>] [[-storesamlresponse] <Boolean>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for AAA Saml action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetAuthenticationsamlaction -name <string>
```

An example how to unset authenticationsamlaction configuration Object(s).

## PARAMETERS

### -Name
Name for the SAML server profile (action). 
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.) pound (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after SAML profile is created.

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

### -metadataurl
This URL is used for obtaining saml metadata.
Note that it fills samlIdPCertName and samlredirectUrl fields so those fields should not be updated when metadataUrl present.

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

### -samlsigningcertname
Name of the SSL certificate to sign requests from ServiceProvider (SP) to Identity Provider (IdP).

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

### -samlredirecturl
URL to which users are redirected for authentication.
Note that if metadateURL is present then this filed should be empty.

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

### -samlacsindex
Index/ID of the metadata entry corresponding to this configuration.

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

### -samluserfield
SAML user ID, as given in the SAML assertion.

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

### -samlrejectunsignedassertion
Reject unsigned SAML assertions.
ON option results in rejection of Assertion that is received without signature.
STRICT option ensures that both Response and Assertion are signed.
OFF allows unsigned Assertions. 
Possible values = ON, OFF, STRICT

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

### -samlissuername
The name to be used in requests sent from Citrix ADC to IdP to uniquely identify Citrix ADC.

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

### -samltwofactor
Option to enable second factor after SAML. 
Possible values = ON, OFF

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

### -defaultauthenticationgroup
This is the default group that is chosen when the authentication succeeds in addition to extracted groups.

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

### -attribute1
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute1.
Maximum length of the extracted attribute is 239 bytes.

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

### -attribute2
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute2.
Maximum length of the extracted attribute is 239 bytes.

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

### -attribute3
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute3.
Maximum length of the extracted attribute is 239 bytes.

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

### -attribute4
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute4.
Maximum length of the extracted attribute is 239 bytes.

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

### -attribute5
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute5.
Maximum length of the extracted attribute is 239 bytes.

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

### -attribute6
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute6.
Maximum length of the extracted attribute is 239 bytes.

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

### -attribute7
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute7.
Maximum length of the extracted attribute is 239 bytes.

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

### -attribute8
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute8.
Maximum length of the extracted attribute is 239 bytes.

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

### -attribute9
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute9.
Maximum length of the extracted attribute is 239 bytes.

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

### -attribute10
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute10.
Maximum length of the extracted attribute is 239 bytes.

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

### -attribute11
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute11.
Maximum length of the extracted attribute is 239 bytes.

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

### -attribute12
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute12.
Maximum length of the extracted attribute is 239 bytes.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute13
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute13.
Maximum length of the extracted attribute is 239 bytes.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute14
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute14.
Maximum length of the extracted attribute is 239 bytes.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute15
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute15.
Maximum length of the extracted attribute is 239 bytes.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attribute16
Name of the attribute in SAML Assertion whose value needs to be extracted and stored as attribute16.
Maximum length of the extracted attribute is 239 bytes.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 27
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attributes
List of attribute names separated by ',' which needs to be extracted. 
Note that preceeding and trailing spaces will be removed. 
Attribute name can be 127 bytes and total length of this string should not cross 2047 bytes. 
These attributes have multi-value support separated by ',' and stored as key-value pair in AAA session.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 28
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -relaystaterule
Boolean expression that will be evaluated to validate the SAML Response.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 29
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -signaturealg
Algorithm to be used to sign/verify SAML transactions. 
Possible values = RSA-SHA1, RSA-SHA256

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 30
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -digestmethod
Algorithm to be used to compute/verify digest for SAML transactions. 
Possible values = SHA1, SHA256

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -requestedauthncontext
This element specifies the authentication context requirements of authentication statements returned in the response. 
Possible values = exact, minimum, maximum, better

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -authnctxclassref
This element specifies the authentication class types that are requested from IdP (IdentityProvider). 
InternetProtocol: This is applicable when a principal is authenticated through the use of a provided IP address. 
InternetProtocolPassword: This is applicable when a principal is authenticated through the use of a provided IP address, in addition to a username/password. 
Kerberos: This is applicable when the principal has authenticated using a password to a local authentication authority, in order to acquire a Kerberos ticket. 
MobileOneFactorUnregistered: This indicates authentication of the mobile device without requiring explicit end-user interaction. 
MobileTwoFactorUnregistered: This indicates two-factor based authentication during mobile customer registration process, such as secure device and user PIN. 
MobileOneFactorContract: Reflects mobile contract customer registration procedures and a single factor authentication. 
MobileTwoFactorContract: Reflects mobile contract customer registration procedures and a two-factor based authentication. 
Password: This class is applicable when a principal authenticates using password over unprotected http session. 
PasswordProtectedTransport: This class is applicable when a principal authenticates to an authentication authority through the presentation of a password over a protected session. 
PreviousSession: This class is applicable when a principal had authenticated to an authentication authority at some point in the past using any authentication context. 
X509: This indicates that the principal authenticated by means of a digital signature where the key was validated as part of an X.509 Public Key Infrastructure. 
PGP: This indicates that the principal authenticated by means of a digital signature where the key was validated as part of a PGP Public Key Infrastructure. 
SPKI: This indicates that the principal authenticated by means of a digital signature where the key was validated via an SPKI Infrastructure. 
XMLDSig: This indicates that the principal authenticated by means of a digital signature according to the processing rules specified in the XML Digital Signature specification. 
Smartcard: This indicates that the principal has authenticated using smartcard. 
SmartcardPKI: This class is applicable when a principal authenticates to an authentication authority through a two-factor authentication mechanism using a smartcard with enclosed private key and a PIN. 
SoftwarePKI: This class is applicable when a principal uses an X.509 certificate stored in software to authenticate to the authentication authority. 
Telephony: This class is used to indicate that the principal authenticated via the provision of a fixed-line telephone number, transported via a telephony protocol such as ADSL. 
NomadTelephony: Indicates that the principal is "roaming" and authenticates via the means of the line number, a user suffix, and a password element. 
PersonalTelephony: This class is used to indicate that the principal authenticated via the provision of a fixed-line telephone. 
AuthenticatedTelephony: Indicates that the principal authenticated via the means of the line number, a user suffix, and a password element. 
SecureRemotePassword: This class is applicable when the authentication was performed by means of Secure Remote Password. 
TLSClient: This class indicates that the principal authenticated by means of a client certificate, secured with the SSL/TLS transport. 
TimeSyncToken: This is applicable when a principal authenticates through a time synchronization token. 
Unspecified: This indicates that the authentication was performed by unspecified means. 
Windows: This indicates that Windows integrated authentication is utilized for authentication. 
Possible values = InternetProtocol, InternetProtocolPassword, Kerberos, MobileOneFactorUnregistered, MobileTwoFactorUnregistered, MobileOneFactorContract, MobileTwoFactorContract, Password, PasswordProtectedTransport, PreviousSession, X509, PGP, SPKI, XMLDSig, Smartcard, SmartcardPKI, SoftwarePKI, Telephony, NomadTelephony, PersonalTelephony, AuthenticatedTelephony, SecureRemotePassword, TLSClient, TimeSyncToken, Unspecified, Windows

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 33
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -customauthnctxclassref
This element specifies the custom authentication class reference to be sent as a part of the Authentication Request that is sent by the SP to SAML IDP.
The input string must be the body of the authentication class being requested. 
Input format: Alphanumeric string or URL specifying the body of the Request.If more than one string has to be provided, then the same can be done by specifying the classes as a string of comma separated values. 
Example input: set authentication samlaction samlact1 -customAuthnCtxClassRef http://www.class1.com/LoA1,http://www.class2.com/LoA2 
.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 34
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -samlbinding
This element specifies the transport mechanism of saml messages. 
Possible values = REDIRECT, POST, ARTIFACT

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 35
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -attributeconsumingserviceindex
Index/ID of the attribute specification at Identity Provider (IdP).
IdP will locate attributes requested by SP using this index and send those attributes in Assertion.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 36
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -sendthumbprint
Option to send thumbprint instead of x509 certificate in SAML request. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 37
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -enforceusername
Option to choose whether the username that is extracted from SAML assertion can be edited in login page while doing second factor. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 38
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -logouturl
SingleLogout URL on IdP to which logoutRequest will be sent on Citrix ADC session cleanup.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 39
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -artifactresolutionserviceurl
URL of the Artifact Resolution Service on IdP to which Citrix ADC will post artifact to get actual SAML token.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 40
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -skewtime
This option specifies the allowed clock skew in number of minutes that Citrix ADC ServiceProvider allows on an incoming assertion.
For example, if skewTime is 10, then assertion would be valid from (current time - 10) min to (current time + 10) min, ie 20min in all.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 41
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -logoutbinding
This element specifies the transport mechanism of saml logout messages. 
Possible values = REDIRECT, POST

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 42
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -forceauthn
Option that forces authentication at the Identity Provider (IdP) that receives Citrix ADC's request. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 43
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -groupnamefield
Name of the tag in assertion that contains user groups.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 44
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -audience
Audience for which assertion sent by IdP is applicable.
This is typically entity name or url that represents ServiceProvider.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 45
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -metadatarefreshinterval
Interval in minutes for fetching metadata from specified metadata URL.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 46
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -storesamlresponse
Option to store entire SAML Response through the life of user session. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 47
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
File Name : Invoke-ADCUnsetAuthenticationsamlaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationsamlaction
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

