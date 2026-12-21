Requirements before downloaded:

Node.js - https://nodejs.org/en/download
Git - https://git-scm.com/install/

After you have downloaded them, follow the steps: When you have downloaded the .ZIP folder there will be a lot of files, but open a terminal and run: 

Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

$t = Get-ChildItem "$env:USERPROFILE\Desktop","$env:USERPROFILE\Downloads" -Directory -ErrorAction SilentlyContinue | Where-Object { $_.Name -match 'kiln' -and (Test-Path (Join-Path $_.FullName 'package.json')) } | Select-Object -First 1; if ($t) { Set-Location $t.FullName; "Now in: $($t.FullName)"; Get-ChildItem } else { "No extracted KILN folder found on Desktop or Downloads" }. 

Then run:

npm install
npm run dev
