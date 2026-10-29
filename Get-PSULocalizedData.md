# Get-PSULocalizedData

## SYNOPSIS
Gets merged localized data for a requested UI culture.

## SYNTAX

```
Get-PSULocalizedData [-ModuleBase] <String> [-Name] <String> [[-UICulture] <String>]
 [[-DefaultUICulture] <String>] [[-Cache] <IDictionary>] [-Force] 
 [<CommonParameters>]
```

## DESCRIPTION
Resolves module localization resources with Resolve-PSULocalizationResource,
imports each data-only PSD1 with Import-PowerShellDataFile, and merges keys in
default, parent, and exact culture order.
More specific cultures override keys
from less specific cultures.

Merged results are always cached in the helper module for fast reuse within the
current runspace.
An optional shared dictionary provides a second cache layer
across PSU app runspaces.
Lookup order is module cache, shared cache, then PSD1
resources.

## EXAMPLES

### EXAMPLE 1
```
$psuConfigStrings = Get-PSULocalizedData -ModuleBase $module.ModuleBase -Name 'PSUConfig' -UICulture 'fr-CH' -DefaultUICulture 'en'
```

Imports and merges the English, French, and Swiss French resources that exist.

### EXAMPLE 2
```
$psuConfigStrings = Get-PSULocalizedData -ModuleBase $module.ModuleBase -Name 'PSUConfig' -UICulture 'fr' -Cache $Cache:LocalizedData
```

Gets localized data using a PSU app-wide cache dictionary.

## PARAMETERS

### -Cache
An optional second-level shared dictionary used across runspaces.
In a PSU app,
pass a synchronized hashtable stored in the app-wide $Cache: scope.
Results read
from this cache are copied into the module-local first-level cache.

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

### -DefaultUICulture
The required fallback culture.
A resource must exist for this culture.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: En
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
Bypasses both cache layers, reloads the localization resources, and replaces the
module-local and optional shared cached values.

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

### -ModuleBase
The base directory of the module that owns the localization resources.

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

### -Name
The base name of the localization resource, normally the consuming module name.

```yaml
Type: String
Parameter Sets: (All)
Aliases: ModuleName

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -UICulture
The requested UI culture.
Defaults to the current process UI culture.
When the
process uses invariant globalization, the configured default culture is used.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: (Get-UICulture).Name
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



