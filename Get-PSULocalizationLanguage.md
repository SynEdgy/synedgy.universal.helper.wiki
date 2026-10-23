# Get-PSULocalizationLanguage

## SYNOPSIS
Gets the available localization languages for a module resource.

## SYNTAX

```
Get-PSULocalizationLanguage [-Name] <String> [[-ModuleBase] <String>] 
 [<CommonParameters>]
```

## DESCRIPTION
Discovers immediate culture directories containing the requested
data-only localization resource at the culture root or in a nested
subfolder.
When ModuleBase is omitted, the
consuming module is resolved from invocation metadata and the first
non-helper module found in the PowerShell call stack.

Both <Name>.strings.psd1 and the compatible <Name>.psd1 resource names
are supported.

## EXAMPLES

### EXAMPLE 1
```
Get-PSULocalizationLanguage -Name 'PSUConfigDemo'
```

Returns languages available for PSUConfigDemo in the calling module.

### EXAMPLE 2
```
Get-PSULocalizationLanguage -ModuleBase $module.ModuleBase -Name $module.Name
```

Returns languages from an explicitly selected module.

## PARAMETERS

### -ModuleBase
The module base containing culture directories.
When omitted, the
command resolves the consuming caller module automatically.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: $(if ($callingModule = ((Get-PSCallStack)[0]).InvocationInfo.MyCommand.Module) { $callingModule.ModuleBase })
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
The base name of the localization resource bundle.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.String
## NOTES

## RELATED LINKS



