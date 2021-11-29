# Invoke-ADCGetTechsupport

## SYNOPSIS
Get Utility configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetTechsupport [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetTechsupport [-Scope <String>] [-Partitionname <String>] [-Upload <Boolean>] [-Proxy <String>]
 [-Casenumber <String>] [-File <String>] [-Description <String>] [-Username <String>] [-Password <String>]
 [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for tech support resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetTechsupport
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetTechsupport -GetAll
```

Get all techsupport data.

### EXAMPLE 3
```
Invoke-ADCGetTechsupport -name <string>
```

Get techsupport object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetTechsupport -Filter @{ 'name'='<value>' }
```

Get techsupport data with a filter.

## PARAMETERS

### -Scope
Use this option to gather data on the present node, all cluster nodes, or for the specified partitions.
The CLUSTER scope generates smaller abbreviated archives for all nodes.
The PARTITION scope collects the admin partition in addition to those specified.
The partitionName option is only required for the PARTITION scope. 
Possible values = NODE, CLUSTER, PARTITION

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Partitionname
Name of the partition.

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Upload
Securely upload the collector archive to Citrix Technical Support using SSL.
MyCitrix credentials will be required.
If used with the -file option, no new collector archive is generated.
Instead, the specified archive is uploaded.
Note that the upload operation time depends on the size of the archive file, and the connection bandwidth.

```yaml
Type: Boolean
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Proxy
Specifies the proxy server to be used when uploading a collector archive.
Use this parameter if the Citrix ADC does not have direct internet connectivity.
The basic format of the proxy string is: "proxy_IP:\<proxy_port\>" (without quotes).
If the proxy requires authentication the format is: "username:password@proxy_IP:\<proxy_port\>".

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Casenumber
Specifies the associated case or service request number if it has already been opened with Citrix Technical Support.

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -File
Specifies the name (with full path) of the collector archive file to be uploaded.
If this is specified, no new collector archive is generated.

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Description
Provides a text description for the the upload, and can be used for logging purposes.

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Username
Specifies My Citrix user name, which is used to login to Citrix upload server.

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Password
Specifies My Citrix password, which is used to login to Citrix upload server.

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Filter
Specify a filter.
-Filter @{ 'name'='\<value\>' }

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: @{ }
Accept pipeline input: False
Accept wildcard characters: False
```

### -GetAll
Retrieve all techsupport object(s).

```yaml
Type: SwitchParameter
Parameter Sets: GetAll
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCGetTechsupport
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/utility/techsupport/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

