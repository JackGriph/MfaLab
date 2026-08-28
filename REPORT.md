# Övning 5.3 — MFA i .NET med TOTP, kontolåsning och recovery codes

Jack Griph

## Genomförda ändringar

| Steg | Vad som gjordes | Var |
|------|-----------------|-----|
| 2–5 | TOTP aktiverat och verifierat med Microsoft Authenticator | Inget kodbyte behövdes, flödet finns i `Components/Account/Pages/Manage/EnableAuthenticator.razor` |
| 7 | Kontolåsning: 5 försök, 15 minuter | `Program.cs` (options) och `Components/Account/Pages/Login.razor` (`lockoutOnFailure`) |
| 8 | Tio recovery codes, verifierad engångsanvändning | `Components/Account/Pages/Manage/GenerateRecoveryCodes.razor` |

## Motivering 1: varför TOTP och inte SMS

<!-- Skriv 3–5 meningar i egna ord. Underlag att väga in:
     - SIM-kapning: operatören kan luras att flytta numret till angriparens SIM.
     - Avlyssning: SS7-svagheter och att SMS visas på låsskärmen.
     - Phishing-proxyer: både SMS och TOTP kan reläas i realtid av en
       angripare som sitter mellan användaren och sajten. TOTP är alltså
       inte phishing-resistent — det är bara passkeys/WebAuthn i det här repot.
     - Motvikten: SMS är fortfarande klart bättre än ingen andra faktor alls,
       och når användare som inte vill installera en app.
     - För just den här appen: TOTP kostar inget per meddelande, kräver ingen
       operatör, och stöds färdigt av Identity. -->

## Motivering 2: antal försök och låsningstid

Vald konfiguration:

```csharp
options.Lockout.MaxFailedAccessAttempts = 5;
options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
options.Lockout.AllowedForNewUsers = true;
```

<!-- Skriv 3–5 meningar i egna ord. Underlag att väga in:
     - Fem försök rymmer normala felskrivningar utan att låsa ute någon.
     - 15 minuter sänker gissningstakten till 20 försök i timmen, vilket gör
       online-brute force meningslös mot ett lösenord med rimlig entropi.
     - Avvägningen mot tillgänglighet: en angripare som kan en e-postadress
       kan låsa ute den riktiga användaren på begäran (denial of service).
       Därför tidsbegränsad låsning i stället för permanent, och därför
       inte lägre än fem försök.
     - Att låsningen släpper av sig själv gör att ingen admin behöver
       kopplas in för varje falsklarm. -->

## Fynd: recovery codes lagras i klartext

Uppgiften kräver att recovery codes lagras hashade, och repots README säger att
"Koderna lagras hashade av Identity". Det stämmer inte.

`UserManager.GenerateNewTwoFactorRecoveryCodesAsync` anropar internt
`ReplaceCodesAsync` i Identitys `UserStore`, som bara sätter ihop koderna med
semikolon och sparar strängen som ett vanligt user token. Ingen hashning sker.
Resultatet går att läsa direkt ur databasen:

```bash
sqlite3 Data/app.db "SELECT Name, Value FROM AspNetUserTokens;"
```

```
AuthenticatorKey | GVQZQFNQMHHOSCYUYYHE2QVY6M7UJVOE
RecoveryCodes    | 9W3BN-336XD;79KFQ-4HQBT;8WDJM-39CJ9; ...
```

Både TOTP-hemligheten och samtliga tio reservkoder ligger alltså i klartext,
till skillnad från lösenorden som är korrekt hashade i kolumnen `PasswordHash`.
En databasdump ger därmed angriparen hela den andra faktorn.

Kravet att varje kod bara fungerar en gång är däremot uppfyllt: vid inlösen
plockar `RedeemCodeAsync` bort koden ur listan. Engångsanvändning och hashad
lagring är två skilda krav, och mallen uppfyller bara det ena.

### Varför en snabb hash inte hade räckt

Om man åtgärdar detta räcker det inte med SHA-256. Jag mätte upp kodernas
entropi genom att generera 50 000 koder med Identitys egen generator: varje kod
är tio tecken ur alfabetet `23456789BCDFGHJKMNPQRTVWXY`, alltså 26^10 ≈ 2^47
möjliga värden. En GPU tar sig igenom den rymden med en snabb hash på några
timmar, och eftersom tio koder lagras samtidigt räcker det att angriparen
träffar en enda av dem. En långsam KDF behövs, till exempel Identitys egen
`IPasswordHasher` med PBKDF2-HMAC-SHA512 och 100 000 iterationer.

Åtgärden ligger utanför den här inlämningen, men fyndet är dokumenterat här.
