# Touch


|                |                 |
| -------------- | --------------- |
| **Platform**   | HackTheBox      |
| **Type**       | machine         |
| **OS**         | Linux           |
| **Difficulty** | Easy            |
| **Release**    | 2026-11-27      |
| **Solved**     | 2026-11-27      |
| **Status**     | Active          |
| **IP**         | `10.129.217.98` |




## TL;DR

```
Recon → <Foothold 벡터> → <User 획득 방법> → <PrivEsc 벡터> → root
```

---

## 1. Recon

### Port Scan

```bash
nmap -p- --min-rate 1000 -oA full 10.129.217.98
```

```
PORT     STATE SERVICE
135/tcp  open  msrpc
3389/tcp open  ms-wbt-server
5985/tcp open  wsman
8443/tcp open  https-alt
```

```bash
nmap -sV -sC -p 135,3389,5985,8443 10.129.217.98
```

```
PORT     STATE SERVICE       VERSION
135/tcp  open  msrpc         Microsoft Windows RPC
3389/tcp open  ms-wbt-server Microsoft Terminal Service
5985/tcp open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-title: Not Found
|_http-server-header: Microsoft-HTTPAPI/2.0
8443/tcp open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
| http-title: Nexion DeviceHub - Login
|_Requested resource was /login
|_http-cors: GET POST PUT OPTIONS
|_http-trane-info: Problem with XML parsing of /evox/about
|_http-server-header: Microsoft-HTTPAPI/2.0
```


| Port | Service                     | Notes                                   |
| :---- | :--------------------------- | :--------------------------------------- |
| 135  | Microsoft Windows RPC       |                                         |
| 3389 | Microsoft Terminal Service  |                                         |
| 5985 | MIcrosoft HTTPAPI httpd 2.0 |                                         |
| 8443 | MIcrosoft HTTPAPI httpd 2.0 | nexion device hub doc reader 로그인 사이트 등장 |




## 2. Enumeration

### 8843 port 서버 디렉토리 탐색

웹 디렉토리 구조 탐색

```bash
ffuf -u http://10.129.217.98:8443/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
```

```markdown
┌──(kali㉿DESKTOP-9M98RTS)-[/mnt/c/Users/NONE/Desktop/htb/touch]
└─$ ffuf -u http://10.129.217.98:8443/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -ac 302

        /'___\  /'___\           /'___\       
       /\ \__/ /\ \__/  __  __  /\ \__/       
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\      
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/      
         \ \_\   \ \_\  \ \____/  \ \_\       
          \/_/    \/_/   \/___/    \/_/       

       2.1.0-dev
________________________________________________

 :: Method           : GET
 :: URL              : http://10.129.217.98:8443/FUZZ
 :: Wordlist         : FUZZ: /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
 :: Follow redirects : false
 :: Calibration      : true
 :: Timeout          : 10
 :: Threads          : 40
 :: Matcher          : Response status: 200-299,301,302,307,401,403,405,500
________________________________________________

login                   [Status: 200, Size: 3572, Words: 122, Lines: 3, Duration: 202ms]
api                     [Status: 403, Size: 35, Words: 2, Lines: 1, Duration: 201ms]
```



다음 ffuf 도구 결과를 통해서 2개의 경로를 알수 있습니다.

- login
- api

api의 경우 login에서 받은 인증 데이터를 바탕으로 요청을 해야 성공하는것 같습니다 따라서 저는 2가지 방법을 생각했습니다

1. 로그인 시스템의 취약점 찾기
2. 다른 서버의 취약점 찾기

로그인 시스템의 취약점 찾기는 해당 문제의 의도와 다른것 같다고 생각해서 다른 서버의 취약점을 찾아보겠습니다.



먼저 5985를 이용하는 서버도 동일한 http 서버이므로 해당 서버부터 ffuf를 이용해서 탐색을 진행해 보겠습니다.



### 5985 port 서버 디렉토리 탐색

```bash
ffuf -u http://10.129.217.98:5985/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
```

```bash
┌──(kali㉿DESKTOP-9M98RTS)-[/mnt/c/Users/NONE/Desktop/htb/touch]
└─$ ffuf -u http://10.129.217.98:5985/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -ac 302

        /'___\  /'___\           /'___\       
       /\ \__/ /\ \__/  __  __  /\ \__/       
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\      
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/      
         \ \_\   \ \_\  \ \____/  \ \_\       
          \/_/    \/_/   \/___/    \/_/       

       2.1.0-dev
________________________________________________

 :: Method           : GET
 :: URL              : http://10.129.217.98:5985/FUZZ
 :: Wordlist         : FUZZ: /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
 :: Follow redirects : false
 :: Calibration      : true
 :: Timeout          : 10
 :: Threads          : 40
 :: Matcher          : Response status: 200-299,301,302,307,401,403,405,500
________________________________________________

:: Progress: [29999/29999] :: Job [1/1] :: 99 req/sec :: Duration: [0:05:07] :: Errors: 1 ::
```



특별한 경로가 있지는 않았습니다. 따라서 이번에는 RPC 서버인 135 번 포트의 특이 사항을 찾아보겠습니다.



### 135 port 서버 RPC 탐색



```bash
impacket-rpcdump 10.129.217.98
```

```bash
┌──(kali㉿DESKTOP-9M98RTS)-[/mnt/c/Users/NONE/Desktop/htb/touch]
└─$ impacket-rpcdump 10.129.217.98
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Retrieving endpoint list from 10.129.217.98
Protocol: N/A 
Provider: N/A 
UUID    : 51A227AE-825B-41F2-B4A9-1AC9557A1018 v1.0 Ngc Pop Key Service
Bindings: 
          ncacn_ip_tcp:10.129.217.98[49664]
          ncalrpc:[samss lpc]
          ncalrpc:[SidKey Local End Point]
          ncalrpc:[protected_storage]
          ncalrpc:[lsasspirpc]
          ncalrpc:[lsapolicylookup]
          ncalrpc:[LSA_EAS_ENDPOINT]
          ncalrpc:[LSA_IDPEXT_ENDPOINT]
          ncalrpc:[lsacap]
          ncalrpc:[LSARPC_ENDPOINT]
          ncalrpc:[securityevent]
          ncalrpc:[audit]
          ncacn_np:\\KIOSK-042[\pipe\lsass]
          ncalrpc:[imsfk]
          ncalrpc:[clipsfk]

Protocol: N/A 
Provider: N/A 
UUID    : 8FB74744-B2FF-4C00-BE0D-9EF9A191FE1B v1.0 Ngc Pop Key Service
Bindings: 
          ncacn_ip_tcp:10.129.217.98[49664]
          ncalrpc:[samss lpc]
          ncalrpc:[SidKey Local End Point]
          ncalrpc:[protected_storage]
          ncalrpc:[lsasspirpc]
          ncalrpc:[lsapolicylookup]
          ncalrpc:[LSA_EAS_ENDPOINT]
          ncalrpc:[LSA_IDPEXT_ENDPOINT]
          ncalrpc:[lsacap]
          ncalrpc:[LSARPC_ENDPOINT]
          ncalrpc:[securityevent]
          ncalrpc:[audit]
          ncacn_np:\\KIOSK-042[\pipe\lsass]
          ncalrpc:[imsfk]
          ncalrpc:[clipsfk]

Protocol: N/A 
Provider: N/A 
UUID    : B25A52BF-E5DD-4F4A-AEA6-8CA7272A0E86 v2.0 KeyIso
Bindings: 
          ncacn_ip_tcp:10.129.217.98[49664]
          ncalrpc:[samss lpc]
          ncalrpc:[SidKey Local End Point]
          ncalrpc:[protected_storage]
          ncalrpc:[lsasspirpc]
          ncalrpc:[lsapolicylookup]
          ncalrpc:[LSA_EAS_ENDPOINT]
          ncalrpc:[LSA_IDPEXT_ENDPOINT]
          ncalrpc:[lsacap]
          ncalrpc:[LSARPC_ENDPOINT]
          ncalrpc:[securityevent]
          ncalrpc:[audit]
          ncacn_np:\\KIOSK-042[\pipe\lsass]
          ncalrpc:[imsfk]
          ncalrpc:[clipsfk]

Protocol: [MS-SAMR]: Security Account Manager (SAM) Remote Protocol 
Provider: samsrv.dll 
UUID    : 12345778-1234-ABCD-EF00-0123456789AC v1.0 
Bindings: 
          ncacn_ip_tcp:10.129.217.98[49664]
          ncalrpc:[samss lpc]
          ncalrpc:[SidKey Local End Point]
          ncalrpc:[protected_storage]
          ncalrpc:[lsasspirpc]
          ncalrpc:[lsapolicylookup]
          ncalrpc:[LSA_EAS_ENDPOINT]
          ncalrpc:[LSA_IDPEXT_ENDPOINT]
          ncalrpc:[lsacap]
          ncalrpc:[LSARPC_ENDPOINT]
          ncalrpc:[securityevent]
          ncalrpc:[audit]
          ncacn_np:\\KIOSK-042[\pipe\lsass]
          ncalrpc:[imsfk]
          ncalrpc:[clipsfk]

Protocol: [MS-RSP]: Remote Shutdown Protocol 
Provider: wininit.exe 
UUID    : D95AFE70-A6D5-4259-822E-2C84DA1DDB0D v1.0 
Bindings: 
          ncacn_ip_tcp:10.129.217.98[49665]
          ncalrpc:[WindowsShutdown]
          ncacn_np:\\KIOSK-042[\PIPE\InitShutdown]
          ncalrpc:[WMsgKRpc0C6E00]

Protocol: N/A 
Provider: winlogon.exe 
UUID    : 76F226C3-EC14-4325-8A99-6A46348418AF v1.0 
Bindings: 
          ncalrpc:[WindowsShutdown]
          ncacn_np:\\KIOSK-042[\PIPE\InitShutdown]
          ncalrpc:[WMsgKRpc0C6E00]
          ncalrpc:[WMsgKRpc0CC551]

Protocol: N/A 
Provider: N/A 
UUID    : FC48CD89-98D6-4628-9839-86F7A3E4161A v1.0 
Bindings: 
          ncalrpc:[dabrpc]
          ncalrpc:[csebpub]
          ncalrpc:[LRPC-efca396d696647f494]
          ncalrpc:[LRPC-1f3a0342622f938b35]
          ncalrpc:[LRPC-43bb54ea780438c578]
          ncalrpc:[LRPC-8f26201b9e72eaaa19]
          ncalrpc:[OLE16F49B1506F858C4457AF3BFBE57]
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : D09BDEB5-6171-4A34-BFE2-06FA82652568 v1.0 
Bindings: 
          ncalrpc:[csebpub]
          ncalrpc:[LRPC-efca396d696647f494]
          ncalrpc:[LRPC-1f3a0342622f938b35]
          ncalrpc:[LRPC-43bb54ea780438c578]
          ncalrpc:[LRPC-8f26201b9e72eaaa19]
          ncalrpc:[OLE16F49B1506F858C4457AF3BFBE57]
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]
          ncalrpc:[LRPC-1f3a0342622f938b35]
          ncalrpc:[LRPC-43bb54ea780438c578]
          ncalrpc:[LRPC-8f26201b9e72eaaa19]
          ncalrpc:[OLE16F49B1506F858C4457AF3BFBE57]
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]
          ncalrpc:[LRPC-43bb54ea780438c578]
          ncalrpc:[LRPC-8f26201b9e72eaaa19]
          ncalrpc:[OLE16F49B1506F858C4457AF3BFBE57]
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]
          ncalrpc:[LRPC-7d8c716edc5141f88e]

Protocol: N/A 
Provider: N/A 
UUID    : 697DCDA9-3BA9-4EB2-9247-E11F1901B0D2 v1.0 
Bindings: 
          ncalrpc:[LRPC-efca396d696647f494]
          ncalrpc:[LRPC-1f3a0342622f938b35]
          ncalrpc:[LRPC-43bb54ea780438c578]
          ncalrpc:[LRPC-8f26201b9e72eaaa19]
          ncalrpc:[OLE16F49B1506F858C4457AF3BFBE57]
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 9B008953-F195-4BF9-BDE0-4471971E58ED v1.0 
Bindings: 
          ncalrpc:[LRPC-1f3a0342622f938b35]
          ncalrpc:[LRPC-43bb54ea780438c578]
          ncalrpc:[LRPC-8f26201b9e72eaaa19]
          ncalrpc:[OLE16F49B1506F858C4457AF3BFBE57]
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 0D47017B-B33B-46AD-9E18-FE96456C5078 v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 95406F0B-B239-4318-91BB-CEA3A46FF0DC v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 4ED8ABCC-F1E2-438B-981F-BB0E8ABC010C v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 0FF1F646-13BB-400A-AB50-9A78F2B7A85A v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 6982A06E-5FE2-46B1-B39C-A2C545BFA069 v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 082A3471-31B6-422A-B931-A54401960C62 v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : FAE436B0-B864-4A87-9EDA-298547CD82F2 v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : E53D94CA-7464-4839-B044-09A2FB8B3AE5 v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 178D84BE-9291-4994-82C6-3F909ACA5A03 v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 4DACE966-A243-4450-AE3F-9B7BCB5315B8 v2.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 2C7FD9CE-E706-4B40-B412-953107EF9BB0 v0.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 88ABCBC3-34EA-76AE-8215-767520655A23 v0.0 
Bindings: 
          ncalrpc:[LRPC-8f26201b9e72eaaa19]
          ncalrpc:[OLE16F49B1506F858C4457AF3BFBE57]
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 76C217BC-C8B4-4201-A745-373AD9032B1A v1.0 
Bindings: 
          ncalrpc:[LRPC-8f26201b9e72eaaa19]
          ncalrpc:[OLE16F49B1506F858C4457AF3BFBE57]
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 55E6B932-1979-45D6-90C5-7F6270724112 v1.0 
Bindings: 
          ncalrpc:[LRPC-8f26201b9e72eaaa19]
          ncalrpc:[OLE16F49B1506F858C4457AF3BFBE57]
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 857FB1BE-084F-4FB5-B59C-4B2C4BE5F0CF v1.0 
Bindings: 
          ncalrpc:[OLE16F49B1506F858C4457AF3BFBE57]
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 20C40295-8DBA-48E6-AEBF-3E78EF3BB144 v2.0 
Bindings: 
          ncalrpc:[OLE16F49B1506F858C4457AF3BFBE57]
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 2513BCBE-6CD4-4348-855E-7EFB3C336DD3 v2.0 
Bindings: 
          ncalrpc:[OLE16F49B1506F858C4457AF3BFBE57]
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 0D3E2735-CEA0-4ECC-A9E2-41A2D81AED4E v1.0 
Bindings: 
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : C605F9FB-F0A3-4E2A-A073-73560F8D9E3E v1.0 
Bindings: 
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 1B37CA91-76B1-4F5E-A3C7-2ABFC61F2BB0 v1.0 
Bindings: 
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 8BFC3BE1-6DEF-4E2D-AF74-7C47CD0ADE4A v1.0 
Bindings: 
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 2D98A740-581D-41B9-AA0D-A88B9D5CE938 v1.0 
Bindings: 
          ncalrpc:[LRPC-97cbc0696ca907e2cf]
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : DD59071B-3215-4C59-8481-972EDADC0F6A v1.0 
Bindings: 
          ncalrpc:[actkernel]
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 0361AE94-0316-4C6C-8AD8-C594375800E2 v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 5824833B-3C1A-4AD2-BDFD-C31D19E23ED2 v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : BDAA0970-413B-4A3E-9E5D-F6DC9D7E0760 v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 3B338D89-6CFA-44B8-847E-531531BC9992 v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 8782D3B9-EBBD-4644-A3D8-E8725381919B v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 085B0334-E454-4D91-9B8C-4134F9E793F3 v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: N/A 
UUID    : 4BEC6BB8-B5C2-4B6F-B2C1-5DA5CF92D0D9 v1.0 
Bindings: 
          ncalrpc:[umpo]

Protocol: N/A 
Provider: sysntfy.dll 
UUID    : C9AC6DB5-82B7-4E55-AE8A-E464ED7B4277 v1.0 Impl friendly name
Bindings: 
          ncalrpc:[LRPC-156c6885cdb0a0935f]
          ncalrpc:[IUserProfile2]
          ncalrpc:[LRPC-eb86a12a246252b086]
          ncalrpc:[senssvc]
          ncalrpc:[LRPC-751caeccddccc57830]

Protocol: N/A 
Provider: N/A 
UUID    : A500D4C6-0DD1-4543-BC0C-D5F93486EAF8 v1.0 
Bindings: 
          ncalrpc:[LRPC-ed894036d38f916ce2]
          ncalrpc:[LRPC-7d8c716edc5141f88e]

Protocol: N/A 
Provider: nsisvc.dll 
UUID    : 7EA70BCF-48AF-4F6A-8968-6A440754D5FA v1.0 NSI server endpoint
Bindings: 
          ncalrpc:[LRPC-e0057c42f86130f1fd]

Protocol: N/A 
Provider: N/A 
UUID    : 4C8D0BEF-D7F1-49F0-9102-CAA05F58D114 v1.0 
Bindings: 
          ncalrpc:[INlmDiagnosticsApi]
          ncalrpc:[LRPC-44a6d99959e2772caa]
          ncalrpc:[OLEF4F22CA1EE66F9D68C7938028150]

Protocol: N/A 
Provider: N/A 
UUID    : BD6CA954-842E-468F-8B07-89CBFA9522DC v1.0 NetworkProfiles Telemetry RPC Interface
Bindings: 
          ncalrpc:[INlmDiagnosticsApi]
          ncalrpc:[LRPC-44a6d99959e2772caa]
          ncalrpc:[OLEF4F22CA1EE66F9D68C7938028150]

Protocol: N/A 
Provider: N/A 
UUID    : 3F787932-3452-4363-8651-6EA97BB373BB v1.0 NSP Rpc Interface
Bindings: 
          ncalrpc:[INlmDiagnosticsApi]
          ncalrpc:[LRPC-44a6d99959e2772caa]
          ncalrpc:[OLEF4F22CA1EE66F9D68C7938028150]

Protocol: N/A 
Provider: N/A 
UUID    : 509BC7AE-77BE-4EE8-B07C-0D096BB44345 v1.0 
Bindings: 
          ncalrpc:[LRPC-08da44541f7927712e]
          ncalrpc:[OLE3DC5FB1D972709BABA995D2929C9]

Protocol: [MS-EVEN6]: EventLog Remoting Protocol 
Provider: wevtsvc.dll 
UUID    : F6BEAFF7-1E19-4FBB-9F8F-B89E2018337C v1.0 Windows Event Log
Bindings: 
          ncacn_ip_tcp:10.129.217.98[49666]
          ncacn_np:\\KIOSK-042[\pipe\eventlog]
          ncalrpc:[eventlog]

Protocol: N/A 
Provider: N/A 
UUID    : 3A9EF155-691D-4449-8D05-09AD57031823 v1.0 
Bindings: 
          ncacn_ip_tcp:10.129.217.98[49667]
          ncalrpc:[ubpmtaskhostchannel]
          ncacn_np:\\KIOSK-042[\PIPE\atsvc]
          ncalrpc:[LRPC-7c866fdebc62b77634]

Protocol: [MS-TSCH]: Task Scheduler Service Remoting Protocol 
Provider: schedsvc.dll 
UUID    : 86D35949-83C9-4044-B424-DB363231FD0C v1.0 
Bindings: 
          ncacn_ip_tcp:10.129.217.98[49667]
          ncalrpc:[ubpmtaskhostchannel]
          ncacn_np:\\KIOSK-042[\PIPE\atsvc]
          ncalrpc:[LRPC-7c866fdebc62b77634]

Protocol: [MS-TSCH]: Task Scheduler Service Remoting Protocol 
Provider: taskcomp.dll 
UUID    : 378E52B0-C0A9-11CF-822D-00AA0051E40F v1.0 
Bindings: 
          ncacn_np:\\KIOSK-042[\PIPE\atsvc]
          ncalrpc:[LRPC-7c866fdebc62b77634]

Protocol: [MS-TSCH]: Task Scheduler Service Remoting Protocol 
Provider: taskcomp.dll 
UUID    : 1FF70682-0A51-30E8-076D-740BE8CEE98B v1.0 
Bindings: 
          ncacn_np:\\KIOSK-042[\PIPE\atsvc]
          ncalrpc:[LRPC-7c866fdebc62b77634]

Protocol: N/A 
Provider: schedsvc.dll 
UUID    : 0A74EF1C-41A4-4E06-83AE-DC74FB1CDD53 v1.0 
Bindings: 
          ncalrpc:[LRPC-7c866fdebc62b77634]

Protocol: N/A 
Provider: N/A 
UUID    : 0D3C7F20-1C8D-4654-A1B3-51563B298BDA v1.0 UserMgrCli
Bindings: 
          ncalrpc:[LRPC-265346e1ce6c706642]
          ncalrpc:[OLEA1B816E336C797C9547D07E77FC8]

Protocol: N/A 
Provider: N/A 
UUID    : B18FBAB6-56F8-4702-84E0-41053293A869 v1.0 UserMgrCli
Bindings: 
          ncalrpc:[LRPC-265346e1ce6c706642]
          ncalrpc:[OLEA1B816E336C797C9547D07E77FC8]

Protocol: N/A 
Provider: nrpsrv.dll 
UUID    : 30ADC50C-5CBC-46CE-9A0E-91914789E23C v1.0 NRP server endpoint
Bindings: 
          ncalrpc:[LRPC-d1a7ea4d73cfda837a]
          ncalrpc:[DNSResolver]

Protocol: N/A 
Provider: dhcpcsvc6.dll 
UUID    : 3C4728C5-F0AB-448B-BDA1-6CE01EB0A6D6 v1.0 DHCPv6 Client LRPC Endpoint
Bindings: 
          ncalrpc:[dhcpcsvc6]
          ncalrpc:[dhcpcsvc]

Protocol: N/A 
Provider: dhcpcsvc.dll 
UUID    : 3C4728C5-F0AB-448B-BDA1-6CE01EB0A6D5 v1.0 DHCP Client LRPC Endpoint
Bindings: 
          ncalrpc:[dhcpcsvc]

Protocol: N/A 
Provider: N/A 
UUID    : 7F1343FE-50A9-4927-A778-0C5859517BAC v1.0 DfsDs service
Bindings: 
          ncacn_np:\\KIOSK-042[\PIPE\wkssvc]
          ncalrpc:[LRPC-17dc400a7f804ff575]

Protocol: N/A 
Provider: N/A 
UUID    : EB081A0D-10EE-478A-A1DD-50995283E7A8 v3.0 Witness Client Test Interface
Bindings: 
          ncalrpc:[LRPC-17dc400a7f804ff575]

Protocol: N/A 
Provider: N/A 
UUID    : F2C9B409-C1C9-4100-8639-D8AB1486694A v1.0 Witness Client Upcall Server
Bindings: 
          ncalrpc:[LRPC-17dc400a7f804ff575]

Protocol: N/A 
Provider: N/A 
UUID    : 3473DD4D-2E88-4006-9CBA-22570909DD10 v5.1 WinHttp Auto-Proxy Service
Bindings: 
          ncalrpc:[LRPC-e1bd4919c8920bdc1d]

Protocol: N/A 
Provider: MPSSVC.dll 
UUID    : 2FB92682-6599-42DC-AE13-BD2CA89BD11C v1.0 Fw APIs
Bindings: 
          ncalrpc:[LRPC-13cd641b987fedf521]
          ncalrpc:[LRPC-1fff5126c5ad2cbcc4]
          ncalrpc:[LRPC-973df8846d8c99b101]
          ncalrpc:[LRPC-211cb08042902ee132]

Protocol: N/A 
Provider: N/A 
UUID    : F47433C3-3E9D-4157-AAD4-83AA1F5C2D4C v1.0 Fw APIs
Bindings: 
          ncalrpc:[LRPC-1fff5126c5ad2cbcc4]
          ncalrpc:[LRPC-973df8846d8c99b101]
          ncalrpc:[LRPC-211cb08042902ee132]

Protocol: N/A 
Provider: MPSSVC.dll 
UUID    : 7F9D11BF-7FB9-436B-A812-B2D50C5D4C03 v1.0 Fw APIs
Bindings: 
          ncalrpc:[LRPC-973df8846d8c99b101]
          ncalrpc:[LRPC-211cb08042902ee132]

Protocol: N/A 
Provider: BFE.DLL 
UUID    : DD490425-5325-4565-B774-7E27D6C09C24 v1.0 Base Firewall Engine API
Bindings: 
          ncalrpc:[LRPC-211cb08042902ee132]

Protocol: N/A 
Provider: N/A 
UUID    : 01CEB31C-6DA7-44F8-B93B-A390DB4F0D97 v1.0 
Bindings: 
          ncalrpc:[LRPC-576ec400461c2bf9bf]

Protocol: N/A 
Provider: N/A 
UUID    : 1A0D010F-1C33-432C-B0F5-8CF4E8053099 v1.0 IdSegSrv service
Bindings: 
          ncalrpc:[LRPC-100d759918376b5029]

Protocol: N/A 
Provider: srvsvc.dll 
UUID    : 98716D03-89AC-44C7-BB8C-285824E51C4A v1.0 XactSrv service
Bindings: 
          ncalrpc:[LRPC-100d759918376b5029]

Protocol: N/A 
Provider: N/A 
UUID    : 78DCCE84-7F13-4139-B8CD-EF222AA0408B v1.0 StateRepository
Bindings: 
          ncalrpc:[LRPC-903f05ed3cf667bd00]
          ncalrpc:[OLE0617D6A84F50950C9B9F45D69AE4]

Protocol: [MS-SCMR]: Service Control Manager Remote Protocol 
Provider: services.exe 
UUID    : 367ABB81-9844-35F1-AD32-98F038001003 v2.0 
Bindings: 
          ncacn_ip_tcp:10.129.217.98[49668]

Protocol: N/A 
Provider: N/A 
UUID    : 29770A8F-829B-4158-90A2-78CD488501F7 v1.0 
Bindings: 
          ncacn_ip_tcp:10.129.217.98[49669]
          ncacn_np:\\KIOSK-042[\pipe\SessEnvPublicRpc]
          ncalrpc:[SessEnvPrivateRpc]
          ncalrpc:[LRPC-751caeccddccc57830]

Protocol: N/A 
Provider: winlogon.exe 
UUID    : 12E65DD8-887F-41EF-91BF-8D816C42C2E7 v1.0 Secure Desktop LRPC interface
Bindings: 
          ncalrpc:[WMsgKRpc0CC551]

Protocol: N/A 
Provider: N/A 
UUID    : B1EF227E-DFA5-421E-82BB-67A6A129C496 v0.0 
Bindings: 
          ncalrpc:[LRPC-77957cc7717f3fc7d2]
          ncalrpc:[OLE559C883DFEFE3793ABB3C0B90A02]

Protocol: N/A 
Provider: N/A 
UUID    : 0FC77B1A-95D8-4A2E-A0C0-CFF54237462B v0.0 
Bindings: 
          ncalrpc:[LRPC-77957cc7717f3fc7d2]
          ncalrpc:[OLE559C883DFEFE3793ABB3C0B90A02]

Protocol: N/A 
Provider: N/A 
UUID    : 8EC21E98-B5CE-4916-A3D6-449FA428A007 v0.0 
Bindings: 
          ncalrpc:[LRPC-77957cc7717f3fc7d2]
          ncalrpc:[OLE559C883DFEFE3793ABB3C0B90A02]

Protocol: N/A 
Provider: N/A 
UUID    : 0F738E20-73C0-4CA8-AA6A-8DFEF545FEA8 v1.0 AppInfo
Bindings: 
          ncalrpc:[LRPC-c60a7c718d3cda6ae2]

Protocol: N/A 
Provider: appinfo.dll 
UUID    : 58E604E8-9ADB-4D2E-A464-3B0683FB1480 v1.0 AppInfo
Bindings: 
          ncalrpc:[LRPC-c60a7c718d3cda6ae2]

Protocol: N/A 
Provider: appinfo.dll 
UUID    : FD7A0523-DC70-43DD-9B2E-9C5ED48225B1 v1.0 AppInfo
Bindings: 
          ncalrpc:[LRPC-c60a7c718d3cda6ae2]

Protocol: N/A 
Provider: appinfo.dll 
UUID    : 5F54CE7D-5B79-4175-8584-CB65313A0E98 v1.0 AppInfo
Bindings: 
          ncalrpc:[LRPC-c60a7c718d3cda6ae2]

Protocol: N/A 
Provider: appinfo.dll 
UUID    : 201EF99A-7FA0-444C-9399-19BA84F12A1A v1.0 AppInfo
Bindings: 
          ncalrpc:[LRPC-c60a7c718d3cda6ae2]

Protocol: N/A 
Provider: N/A 
UUID    : 0497B57D-2E66-424F-A0C6-157CD5D41700 v1.0 AppInfo
Bindings: 
          ncalrpc:[LRPC-c60a7c718d3cda6ae2]

Protocol: N/A 
Provider: N/A 
UUID    : C503F532-443A-4C69-8300-CCD1FBDB3839 v2.0 
Bindings: 
          ncalrpc:[LRPC-8e35994333b5439d8e]
          ncalrpc:[OLEFC3C190050A36835B00A97404C17]

Protocol: N/A 
Provider: N/A 
UUID    : E8748F69-A2A4-40DF-9366-62DBEB696E26 v0.0 
Bindings: 
          ncalrpc:[LRPC-b4e27d8f79c16f5169]

Protocol: N/A 
Provider: wscsvc.dll 
UUID    : 06BBA54A-BE05-49F9-B0A0-30F790261023 v1.0 Security Center
Bindings: 
          ncalrpc:[LRPC-4d2a7471f7206eeaba]
          ncalrpc:[OLEA602F5DB457017469A04689BB4EE]

Protocol: N/A 
Provider: N/A 
UUID    : A4B8D482-80CE-40D6-934D-B22A01A44FE7 v1.0 LicenseManager
Bindings: 
          ncalrpc:[LicenseServiceEndpoint]

[*] Received 266 endpoints.
```



해당 정보는 microsoft window service rpc 통신에 관한 내용이며 위 내용들에 대해서 자세하게 궁금하다면 개인 블로그를 참고해 주세요!

&lt;블로그 링크&gt;



ncacn\_ip\_tcp:10.129.217.98\[49664\]   ← TCP 직접

ncacn\_np:\\\\KIOSK-042\[\\pipe\\lsass\]    ← SMB의 명명된 파이프 위

ncalrpc:\[...\]                        ← 같은 PC 안(로컬 전용)



```bash
Protocol: [MS-SAMR]: Security Account Manager (SAM) Remote Protocol 
Provider: samsrv.dll 
UUID    : 12345778-1234-ABCD-EF00-0123456789AC v1.0 
Bindings: 
          ncacn_ip_tcp:10.129.217.98[49664]
          ncalrpc:[samss lpc]
          ncalrpc:[SidKey Local End Point]
          ncalrpc:[protected_storage]
          ncalrpc:[lsasspirpc]
          ncalrpc:[lsapolicylookup]
          ncalrpc:[LSA_EAS_ENDPOINT]
          ncalrpc:[LSA_IDPEXT_ENDPOINT]
          ncalrpc:[lsacap]
          ncalrpc:[LSARPC_ENDPOINT]
          ncalrpc:[securityevent]
          ncalrpc:[audit]
          ncacn_np:\\KIOSK-042[\pipe\lsass]
          ncalrpc:[imsfk]
          ncalrpc:[clipsfk]
```



해당 interface가 MS 서버 시스템에서 사용하는 계정 데이터베이스 원격 조회 관리 RPC 프로토콜입니다.



&nbsp;

&nbsp;

## 3. Foothold

### Vulnerability

&lt;취약점 종류, 원인, CVE 등&gt;

### Exploitation

&lt;단계별 익스플로잇 과정&gt;

```bash
# payload / commands
```

## 4. User

&lt;초기 쉘에서 user 계정으로 이동한 과정 (크리덴셜 발견, lateral movement 등)&gt;

```bash
# commands
```

## 5. Privilege Escalation

### Enumeration

```bash
sudo -l
find / -perm -4000 -type f 2>/dev/null
```

<linpeas / winPEAS 결과 중 주목한 부분>

### Exploitation

<root / Administrator 권한 획득 과정>

```bash
# commands
```

## Flags

<details>
<summary>user.txt</summary>

```
<hash>
```

</details>

<details>
<summary>root.txt</summary>

```
<hash>
```

</details>

## Credentials


| User   | Password / Hash | Source            |
| :------ | :--------------- | :----------------- |
| <user> | <password>      | &lt;어디서 발견했는지&gt; |


## Lessons Learned

- MSRPC
- RPC
- enum4linux-ng
- 

## References

- &lt;CVE, 블로그, 문서 링크&gt;