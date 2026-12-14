# <Machine Name>

| | |
|---|---|
| **Platform** | HackTheBox |
| **Type** | <Machine / Challenge / Sherlock> |
| **OS** | <Linux / Windows / FreeBSD> |
| **Difficulty** | <Easy / Medium / Hard / Insane> |
| **Release** | <YYYY-MM-DD> |
| **Solved** | <YYYY-MM-DD> |
| **Status** | <Active / Retired> |
| **IP** | `10.10.11.xxx` |

> ⚠️ HTB 규정상 **Active** 머신의 풀이는 공개하면 안 됩니다. 머신이 **Retired** 된 이후에 push 하세요.

## TL;DR

<공격 흐름을 한두 줄로 요약>

```
Recon → <Foothold 벡터> → <User 획득 방법> → <PrivEsc 벡터> → root
```

---

## 1. Recon

### Port Scan

```bash
nmap -sC -sV -p- --min-rate 5000 -oN nmap/full 10.10.11.xxx
```

```
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH x.x
80/tcp open  http    nginx x.x
```

| Port | Service | Notes |
|:-----|:--------|:------|
| 22 | SSH | <버전, 특이사항> |
| 80 | HTTP | <리다이렉트 도메인 등> |

```bash
echo "10.10.11.xxx <machine>.htb" | sudo tee -a /etc/hosts
```

## 2. Enumeration

### <Service / Port>

<웹 페이지 구조, 디렉터리/서브도메인 브루트포스, 기술 스택, 발견한 내용>

```bash
ffuf -u http://<machine>.htb/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
```

## 3. Foothold

### Vulnerability

<취약점 종류, 원인, CVE 등>

### Exploitation

<단계별 익스플로잇 과정>

```bash
# payload / commands
```

## 4. User

<초기 쉘에서 user 계정으로 이동한 과정 (크리덴셜 발견, lateral movement 등)>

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

| User | Password / Hash | Source |
|:-----|:----------------|:-------|
| <user> | <password> | <어디서 발견했는지> |

## Lessons Learned

- <새로 배운 것, 막혔던 부분, 다음에 기억할 것>

## References

- <CVE, 블로그, 문서 링크>
