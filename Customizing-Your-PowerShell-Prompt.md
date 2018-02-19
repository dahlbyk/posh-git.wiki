PowerShell allows you to customize your prompt to show whatever information you want.
In PowerShell, the "prompt" text is provided by a function named `prompt`.
PowerShell provides you with a default `prompt` function that is defined as:
```
# Built-in, default PowerShell prompt
function prompt {
    "PS $($ExecutionContext.SessionState.Path.CurrentLocation)$('>' * ($nestedPromptLevel + 1)) "
}
```
When you run `Import-Module posh-git`, posh-git checks to see if the PowerShell default prompt is the current prompt.
If it is, then posh-git will install a posh-git default prompt that looks like this in v0.x:

![C:\Users\Keith\GitHub\posh-git [master ≡]> ](https://github.com/dahlbyk/posh-git/wiki/images/PromptNoAbbrevHome.png "C:\Users\Keith\GitHub\posh-git [master ≡]> ")

And looks like this in v1:

![C:\Users\Keith\GitHub\posh-git [master ≡]> ](https://github.com/dahlbyk/posh-git/wiki/images/PromptDefault.png "C:\Users\Keith\GitHub\posh-git [master ≡]> ")

## V0.x - Customizing the posh-git prompt

You can tweak the posh-git prompt with the settings in `$GitPromptSettings`.  For example, you can make the posh-git default prompt span two lines with the following setting:

```powershell
$GitPromptSettings.AfterText += "`n"
```

This results in the following prompt that provides plenty of room to type commands without wrapping e.g.:

![C:\Users\Keith\GitHub\posh-git [master ≡]&#10;> ](https://github.com/dahlbyk/posh-git/wiki/images/PromptTwoLine.png "C:\Users\Keith\GitHub\posh-git [master ≡]&#10;> ")

You can also customize the default prompt prefix text e.g.:

```powershell
$GitPromptSettings.DefaultPromptPrefix = '$(Get-Date -f "MM-dd HH:mm:ss") '
```

This will change the prompt to:

```powershell
02-18 21:17:07 C:\Users\Keith\GitHub\posh-git [master ≡ +0 ~1 -0 !]>
```
And if you would prefer to have any path under your home directory abbreviated with ~, you can change this setting:
```powershell
$GitPromptSettings.DefaultPromptAbbreviateHomeDirectory = $true
```
This will change the prompt to the one shown below:
```powershell
~\GitHub\posh-git [master ≡ +0 ~1 -0 !]>
```
## Creating your own prompt function
If such tweaks aren't sufficient for your needs, you can override both the built-in PowerShell prompt and the posh-git prompt functions by defining a function named `prompt` in your PowerShell profile script.  
This profile script is located at `$Home\Documents\WindowsPowerShell\profile.ps1`.
If the file doesn't exist, then create it. 
Then place the following function in the profile script:
```
function prompt {
    Write-Host $ExecutionContext.SessionState.Path.CurrentLocation -ForegroundColor Cyan
    "$('>' * ($nestedPromptLevel + 1)) "
}
```
This prompt function illustrates a few features of the PowerShell prompt functions.
First, a string that is output by a function cannot indicate a color that should be used to display the string.
Well, at least not on Windows 8.1 and below.

In Windows 10 and on Linux and macOS, PowerShell can utilize ANSI sequences to colorize parts of the string.
For this example, let's assume we're running on PowerShell v4 on Windows 7.
The `Write-Host` command allows us to output text, the current path in this case, with a different foreground and/or background color.
`Write-Host` host also outputs a newline by default, so the `> ` prompt will appear on the line below the path e.g.:
```powershell
C:\Users
> _
```
Now let's look at how to integrate posh-git's Git status summary information into your prompt.
Open your profile script by executing `powershell_ise $profile.CurrentUserAllHosts`.
Insert the following prompt function **before** the line that imports the posh-git module.
```
function prompt {
    $origLastExitCode = $LASTEXITCODE
    Write-Host $ExecutionContext.SessionState.Path.CurrentLocation -NoNewline
    Write-VcsStatus
    $LASTEXITCODE = $origLastExitCode
    "$('>' * ($nestedPromptLevel + 1)) "
}

Import-Module posh-git
```
This results in a PowerShell prompt with both the current path and Git status summary information on a single line:
```powershell
C:\Users\Keith\GitHub\posh-git [rkeithhill/more-readme-tweaks +0 ~1 -0 | +0 ~1 -0 !]> _
```
Nice!  But that doesn't leave much room to type a command without the command wrapping to the next line.
Personally, I prefer to display my Git status summary information and current path on the line above the prompt, like this:
```
function prompt {
    $origLastExitCode = $LASTEXITCODE
    Write-VcsStatus
    Write-Host $ExecutionContext.SessionState.Path.CurrentLocation
    $LASTEXITCODE = $origLastExitCode
    "$('>' * ($nestedPromptLevel + 1)) "
}

Import-Module posh-git
```
This gives us the prompt:
```powershell
 [rkeithhill/more-readme-tweaks +0 ~1 -0 | +0 ~1 -0 !]C:\Users\Keith\GitHub\posh-git
> _
```
This puts the prompt cursor on its own line giving me plenty of room to type commands without them wrapping.
However, this is not quite right.
I have an extra space before the Git status summary and no space before the current path.
This is where having the `$global:GitPromptSettings` is useful for further customization.
The text that appears at the start of the Git status summary is provided by `$global:GitPromptSettings.BeforeText` which defaults to `" ["`.
To see all the settings in `$global:GitPromptSettings`, simply execute `$global:GitPromptSettings` at the PowerShell prompt.
Let's change that setting and add a space before the current path and let's put some color in our path as well:
```
function prompt {
    $origLastExitCode = $LASTEXITCODE
    Write-VcsStatus
    Write-Host $ExecutionContext.SessionState.Path.CurrentLocation -ForegroundColor Green
    $LASTEXITCODE = $origLastExitCode
    "$('>' * ($nestedPromptLevel + 1)) "
}

Import-Module posh-git
$global:GitPromptSettings.BeforeText = '['
$global:GitPromptSettings.AfterText  = '] '
```
This gives us the prompt:
```powershell
[rkeithhill/more-readme-tweaks +0 ~1 -0 | +0 ~1 -0 !] C:\Users\Keith\GitHub\posh-git
> _
```
This is better with spaces in the right places.

Hopefully, you can see various ways you can customize your prompt to your liking.

Here are a couple of more variations on the prompt function that deal with long paths.
First, here is an example that will collapse the home dir part of your path e.g. `C:\Users\<your-username>` to just `~`:
```
function prompt {
    $origLastExitCode = $LASTEXITCODE
    Write-VcsStatus

    $curPath = $ExecutionContext.SessionState.Path.CurrentLocation.Path
    if ($curPath.ToLower().StartsWith($Home.ToLower()))
    {
        $curPath = "~" + $curPath.SubString($Home.Length)
    }

    Write-Host $curPath -ForegroundColor Green
    $LASTEXITCODE = $origLastExitCode
    "$('>' * ($nestedPromptLevel + 1)) "
}

Import-Module posh-git
$global:GitPromptSettings.BeforeText = '['
$global:GitPromptSettings.AfterText  = '] '
```
This gives us a prompt with a shortened current path:
```powershell
[rkeithhill/more-readme-tweaks +0 ~1 -0 | +0 ~1 -0 !] ~\GitHub\posh-git
> _
```
The following prompt function allows you to set a max length for the current path:
```
function prompt {
    $origLastExitCode = $LASTEXITCODE
    Write-VcsStatus

    $maxPathLength = 40
    $curPath = $ExecutionContext.SessionState.Path.CurrentLocation.Path
    if ($curPath.Length -gt $maxPathLength) {
        $curPath = '...' + $curPath.SubString($curPath.Length - $maxPathLength + 3)
    }

    Write-Host $curPath -ForegroundColor Green
    $LASTEXITCODE = $origLastExitCode
    "$('>' * ($nestedPromptLevel + 1)) "
}

Import-Module posh-git
$global:GitPromptSettings.BeforeText = '['
$global:GitPromptSettings.AfterText  = '] '
```
This gives us a prompt with a current path that is never greater than 40 characters.
```powershell
[rkeithhill/more-readme-tweaks +0 ~1 -0 | +0 ~1 -0 !] ...sers\Keith\GitHub\posh-git
> _
```
For more in-depth information on PowerShell prompts, see the online PowerShell help topic [about_prompts](https://msdn.microsoft.com/en-us/powershell/reference/5.1/microsoft.powershell.core/about/about_prompts).
