---
external help file: Microsoft.Dism.PowerShell.dll-Help.xml
Module Name: Dism
online version: https://learn.microsoft.com/powershell/module/dism/expand-windowscustomdataimage?view=windowsserver2025-ps&wt.mc_id=ps-gethelp
schema: 2.0.0
---

# Expand-WindowsCustomDataImage

## SYNOPSIS
Expands a custom data image.

## SYNTAX

```
Expand-WindowsCustomDataImage -ImagePath <String> -CustomDataImage <String> [-SingleInstance]
 [-LogPath <String>] [-ScratchDirectory <String>] [-LogLevel <LogLevel>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
The **Expand-WindowsCustomDataImage** cmdlet expands a custom data image.
Single instance files apply to the operating system partition that is contained in a custom data image in the recovery folder on the device.

## EXAMPLES

### Example 1: Expand a custom data image
```

```

## PARAMETERS

### -CustomDataImage
Specifies the custom data of a Windows image captured in a WIM container.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ImagePath
Specifies the location of a WIM file.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -LogLevel
Specifies the maximum output level shown in the logs.
The default log level is 3.
The accepted values are as follows:
- 1 = Errors only
- 2 = Errors and warnings
- 3 = Errors, warnings, and information
- 4 = All of the information listed previously, plus debug output

```yaml
Type: LogLevel
Parameter Sets: (All)
Aliases: LL

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -LogPath
Specifies the full path and file name to log to.
If not set, the default is \`%WINDIR%\Logs\Dism\dism.log\`.
In Windows PE, the default directory is the RAMDISK scratch space which can be as low as 32 MB.
The log file will automatically be archived.
The archived log file will be saved with .bak appended to the file name and a new log file will be generated.
Each time the log file is archived the .bak file will be overwritten.
When using a network share that is not joined to a domain, use the net use command together with domain credentials to set access permissions before you set the log path for the DISM log.

```yaml
Type: String
Parameter Sets: (All)
Aliases: LP

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ScratchDirectory
Specifies a temporary directory that will be used when extracting files for use during servicing.
The directory must exist locally.
If not specified, the \`\Windows\%Temp%\` directory will be used, with a subdirectory name of a randomly generated hexadecimal value for each run of DISM.
Items in the scratch directory are deleted after each operation.
You should not use a network share location as a scratch directory to expand a package (.cab or .msu file) for installation.
The directory used for extracting files for temporary usage during servicing should be a local directory.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SingleInstance
Indicates that this cmdlet changes the custom data files applied on the operating system partition to file pointers backed up by the file payloads in the custom data image.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ProgressAction
{{ Fill ProgressAction Description }}

```yaml
Type: ActionPreference
Parameter Sets: (All)
Aliases: proga

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.String
## OUTPUTS

### Microsoft.Dism.Commands.OfflineImageObject
## NOTES

## RELATED LINKS

[Online Version](https://learn.microsoft.com/powershell/module/dism/expand-windowscustomdataimage?view=windowsserver2025-ps&wt.mc_id=ps-gethelp)

[Expand-WindowsImage](./Expand-WindowsImage.md)

