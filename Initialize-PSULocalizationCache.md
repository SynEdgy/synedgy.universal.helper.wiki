# Initialize-PSULocalizationCache

## SYNOPSIS
Initializes localization dictionaries for every available language.

## SYNTAX

```
Initialize-PSULocalizationCache [-Name] <String> [[-ModuleBase] <String>] [[-DefaultUICulture] <String>]
 [[-Cache] <IDictionary>] [-Force] [<CommonParameters>]
```

## DESCRIPTION
Discovers the languages available for a named localization resource,
loads each dictionary, and optionally replaces the contents of a
caller-supplied cache.
The consuming module base is discovered during
parameter binding when ModuleBase is omitted.

## EXAMPLES

### EXAMPLE 1
```
Initialize-PSULocalizationCache -Name 'PSUConfigDemo' -Cache $Cache:PSUConfigLocalization
```

Loads every PSUConfigDemo language into the supplied app-wide cache.

## PARAMETERS

### -Cache
An optional dictionary to replace with language-keyed localized data.

```yaml
Type: IDictionary
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -DefaultUICulture
The fallback culture whose localization resource is required.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: En
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
Bypasses the underlying localized-data caches.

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
The mandatory base name of the localization resource bundle.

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



