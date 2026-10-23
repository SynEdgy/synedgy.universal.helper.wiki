# Resolve-PSULocalizationResource

## SYNOPSIS
Resolves localized data resources for a requested UI culture.

## SYNTAX

```
Resolve-PSULocalizationResource [-ModuleBase] <String> [-Name] <String> [[-UICulture] <String>]
 [[-DefaultUICulture] <String>] [<CommonParameters>]
```

## DESCRIPTION
Resolves data-only PSD1 localization files stored at the root or recursively
beneath culture folders directly below a module base directory.
Resources are
returned in merge order: configured default culture, requested parent cultures,
and requested exact culture.

The preferred resource name is <Name>.strings.psd1.
<Name>.psd1 is supported as
a compatibility fallback when the preferred file is absent.

## EXAMPLES

### EXAMPLE 1
```
Resolve-PSULocalizationResource -ModuleBase $module.ModuleBase -Name $module.Name -UICulture 'fr-CH' -DefaultUICulture 'en'
```

Returns resources in the order en, fr, fr-CH when all three files exist.

## PARAMETERS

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
Aliases:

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

### System.Management.Automation.PSCustomObject
## NOTES

## RELATED LINKS



