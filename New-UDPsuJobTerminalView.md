# New-UDPsuJobTerminalView

## SYNOPSIS
Renders a terminal-style view for a PowerShell Universal job.

## SYNTAX

```
New-UDPsuJobTerminalView [-JobId] <Int64> [[-AppToken] <String>] [[-UniversalServerUrl] <String>]
 [[-MaxRows] <Int32>] [-IncludeStructuredTable] [[-JobStatus] <String>] [[-JobOutputSnapshot] <Object[]>]
 [[-ElementId] <String>] [[-AutoRefreshInterval] <Int32>] [[-Theme] <String>] [[-CustomCss] <String>]
 [-HideLineNumbers] [-HideTimestamps] [[-Language] <String>] [[-DefaultUILanguage] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Displays job output in a terminal-style window.
The terminal content panel is a
New-UDDynamic that refreshes on demand via a button click, fetching the latest
output from Get-PSUJobOutput each time.
If a refresh runspace cannot fetch live
output, the component renders JobOutputSnapshot instead and displays the fetch
error rather than showing a blank terminal.
The structured events tab and status
bar are rendered once from the initial fetch at page load.

Uses private helpers from synedgy.universal.helper: ConvertFrom-PsuJobOutputEntry,
Convert-AnsiToHtml, Convert-PlainTextToHtml.

## EXAMPLES

### EXAMPLE 1
```
New-UDPsuJobTerminalView -JobId 10494 -AppToken $secret:automation_bot_token -IncludeStructuredTable -AutoRefreshInterval 10
```

### EXAMPLE 2
```
# Force light theme regardless of PSU's ambient theme
New-UDPsuJobTerminalView -JobId 10494 -Theme Light
```

### EXAMPLE 3
```
# Hide line numbers and timestamps by default for first-time viewers
New-UDPsuJobTerminalView -JobId 10494 -HideLineNumbers -HideTimestamps
```

## PARAMETERS

### -AppToken
PSU app token used with UniversalServerUrl to call Get-PSUJobOutput through the
Management API.
It is not used when UniversalServerUrl is omitted.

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

### -AutoRefreshInterval
Interval in seconds for auto-refreshing the terminal output when the job is active
(not in a terminal state).
Defaults to 5.
Set to 0 to disable auto-refresh entirely.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 5
Accept pipeline input: False
Accept wildcard characters: False
```

### -CustomCss
Optional raw CSS appended after the theme rules, so it naturally overrides them.
For example, override a single color variable:
'#psu-job-terminal-123 { --psu-term-accent: #ff00ff; }'.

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

### -DefaultUILanguage
Module-configured default language used before the mandatory English
fallback.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: En
Accept pipeline input: False
Accept wildcard characters: False
```

### -ElementId
Root element id.
Defaults to "psu-job-terminal-<JobId>".

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: ('psu-job-terminal-{0}' -f $JobId)
Accept pipeline input: False
Accept wildcard characters: False
```

### -HideLineNumbers
Hides line numbers by default for a first-time viewer (shown by default when
omitted).
Once a viewer manually toggles line numbers, their choice is remembered
in the browser's localStorage and takes precedence over this default on later
visits.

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

### -HideTimestamps
Hides timestamps by default for a first-time viewer (shown by default when
omitted).
Once a viewer manually toggles timestamps, their choice is remembered in
the browser's localStorage and takes precedence over this default on later visits.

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

### -IncludeStructuredTable
Include a structured events tab alongside the terminal view.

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

### -JobId
The PSU job identifier to render output for.

```yaml
Type: Int64
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -JobOutputSnapshot
Pre-fetched job output records used as fallback data for the terminal and
structured views when their live refresh runspace cannot retrieve output.

```yaml
Type: Object[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: @()
Accept pipeline input: False
Accept wildcard characters: False
```

### -JobStatus
Current job status string (passed to the terminal dynamic for context).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Language
Requested language for the component-owned job-terminal resource.
Defaults to English for backward compatibility.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: En
Accept pipeline input: False
Accept wildcard characters: False
```

### -MaxRows
Maximum number of most-recent output rows to render.
Use 0 for no limit.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Theme
'Auto' (default) follows PSU's own theme switch live (PSU sets a `data-theme`
attribute on <html> that updates instantly when the user toggles it, with no page
reload), so this component's colors and icon variant switch automatically.
'Light'
or 'Dark' force that theme for this component instance regardless of the ambient
PSU theme.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: Auto
Accept pipeline input: False
Accept wildcard characters: False
```

### -UniversalServerUrl
PSU server URL passed to Get-PSUJobOutput as ComputerName.
When omitted,
Get-PSUJobOutput is called with Integrated.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS



