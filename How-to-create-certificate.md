New-SelfSignedCertificate -Type Custom -Subject "CN=Anilibria Software, O=Anilibria Corporation, C=US" -KeyUsage DigitalSignature -FriendlyName "Anilibria.UW" -CertStoreLocation "Cert:\CurrentUser\My" -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") -NotAfter (Get-Date).AddMonths(96)

$password = ConvertTo-SecureString -String <you pass> -Force -AsPlainText
Export-PfxCertificate -cert "Cert:\CurrentUser\My\<you thumbprint>" -FilePath <your path to certificte>localcert.pfx -Password $password