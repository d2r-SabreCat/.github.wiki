to get a login token
```
https://us.battle.net/login/en/?externalChallenge=login&app=OSI
```

to set the token
```
function Set-Token {
    param (
        [string]$token
    )

    $entropy = [byte[]](0xc8, 0x76, 0xf4, 0xae, 0x4c, 0x95, 0x2e, 0xfe, 0xf2, 0xfa, 0x0f, 0x54, 0x19, 0xc0, 0x9c, 0x43)

    # Convert the token to a byte array
    $tokenBytes = [System.Text.Encoding]::UTF8.GetBytes($token)

    # Encrypt the token
    $protectedData = [System.Security.Cryptography.ProtectedData]::Protect($tokenBytes, $entropy, [System.Security.Cryptography.DataProtectionScope]::CurrentUser)

    # Set registry values
    $path = "HKCU:\SOFTWARE\Blizzard Entertainment\Battle.net\Launch Options\OSI"
    Set-ItemProperty -Path $path -Name "REGION" -Value "US"
    Set-ItemProperty -Path $path -Name "WEB_TOKEN" -Value $protectedData
}
```

to run d2r
```
d2r.exe -uid OSI 
```