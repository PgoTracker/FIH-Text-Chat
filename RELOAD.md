# Text Chat reload adapter

The upstream checkout at 2f9c0cffde6ccc818010e4516a7d6e2d1b3630bb contains only a README. The ReleasePatch project is included here. Use the original TextChat.dll from the audited release, and keep the result separate from the installed mod.

Run this folder's Build-Reload.ps1 with -GameDir, -OriginalDll and -OutputDll. It requires PowerShell 7 and the .NET 10 SDK. The output file must be new. Live testing is pending. Test two disable and enable cycles and verify there are no duplicate controls or callbacks.
