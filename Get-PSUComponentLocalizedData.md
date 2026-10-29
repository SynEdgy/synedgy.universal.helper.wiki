# Get-PSUComponentLocalizedData

## SYNOPSIS
Gets localized strings for a PowerShell Universal component.

## SYNTAX

```
Get-PSUComponentLocalizedData [-Name] <String> [[-Language] <String>] [[-DefaultUILanguage] <String>]
 [[-ModuleBase] <String>] [[-Cache] <IDictionary>] [<CommonParameters>]
```

## DESCRIPTION
Resolves a component's requested language against its resource-backed
cultures, then falls back to the module-configured default language and
finally English.
The resulting dictionary uses the localization
module's existing runspace cache and an optional shared cache.

## EXAMPLES

### EXAMPLE 1
```
$psuConfigAddUserButtonStringsParameters = @{
    Name              = 'PSUConfig.AddUserButton'
    Language          = 'fr-CH'
    DefaultUILanguage = 'en'
    Cache             = $Cache:PSULocalization
}
$psuConfigAddUserButtonStrings = Get-PSUComponentLocalizedData @psuConfigAddUserButtonStringsParameters
```

Gets the best available component strings and uses the shared cache
when one is supplied.

## PARAMETERS

### -Cache
An optional synchronized dictionary shared across PSU app runspaces.

```yaml
Type: IDictionary
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -DefaultUILanguage
The owning module's configured default UI language.
English is used
when this value has no matching resource.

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

### -Language
The language requested by the page or parent component.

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

### -ModuleBase
The module base containing the component resources.
When omitted, the
consuming module is resolved during parameter binding.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: $(if ($callingModule = ((Get-PSCallStack)[0]).InvocationInfo.MyCommand.Module) { $callingModule.ModuleBase })
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
The component localization resource bundle name.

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

### System.Collections.Hashtable
## NOTES

## RELATED LINKS



