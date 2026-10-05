## Publicar pacote no nuget privado da HW

Gerar o pacote NuGet com as DLLs dos projetos referenciados:

```pwsh
cd NFe.Danfe.OpenFast

dotnet clean NFe.Danfe.OpenFast.csproj -c Release
dotnet restore NFe.Danfe.OpenFast.csproj
dotnet build NFe.Danfe.OpenFast.csproj -c Release

# Mudar para versão correta
dotnet pack NFe.Danfe.OpenFast.csproj `
  -c Release `
  --no-build `
  --no-restore `
  -p:PackageId="Zeus.Net.NFe.NFCe.OpenFastReport" `
  -p:PackageVersion=1.0.13 `
  -o .\artifacts
```

Publicar pacote no repositório privado:

```pwsh
$env:NUGET_HW_USER = Read-Host "User"
$env:NUGET_HW_PASS = Read-Host "Pass"
$env:NUGET_HW_APIKEY = Read-Host "API Key"

dotnet nuget push `
  .\artifacts\Zeus.Net.NFe.NFCe.OpenFastReport.1.0.13.nupkg `
  -s https://nuget.hwsistemasti.com.br/v3/index.json `
  -k $env:NUGET_HW_APIKEY
```
