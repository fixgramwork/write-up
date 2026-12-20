 
  # Knife

| | |
|---|---|
| **Platform** | HackTheBox |
| **Type** | Machine |
| **OS** | Linux |
| **Difficulty** | Easy |
| **Release** | 2026-12-19 |
| **Solved** | 2026-12-19 |
| **Status** | Retired |
| **IP** | `10.129.122.38` |

---

```
> ip=10.129.122.38
> echo $ip

```

## 1. How many TCP ports are open on Knife?

```shell
> nmap -p- --min-rate 1000 -oA full $ip
```

- answer : 2

## 2. What version of PHP is running on the webserver?

```shell
ffuf -u http://10.129.123.28/FUZZ -w /usr/share/wordlists/dirb/common.txt
```

ffuf 결과에서 index.php라는 경로를 찾았습니다. 해당 경로로 요청을 보내보겠습니다.

```shell
curl -I 10.129.123.28/index.php
```

![[Pasted image 20261220221122.png]]

X-Powered-By라는 헤더에 PHP/8.1.0-dev라는 서버 정보를 볼수 있었습니다.

- answer : 8.1.0-dev


## 3. What HTTP request header can be added to get code execution in this version of PHP?

2번의 결과를 바탕으로 인터넷에 해당 취약점을 검새해 보면 expoitdb에서 User-Agentt라는 헤더 데이터를 이용해서 RCE 취약점을 발생시키는 것을 볼수 있습니다.

google.com/search?q=8.1.0-dev&oq=8.1.0-dev&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIGCAEQRRg9MgYIAhBFGD3SAQgyNDY1ajBqN6gCALACAA&sourceid=chrome&source=chrome.ob&ie=UTF-8

![[Pasted image 20261220221028.png]]

- answer : User-Agentt


## 4. What user is the web server running as?

exploit db에 있는 shell script를 이용해서 서버에 원격 명령 실행을 진행하겠습니다.

![[Pasted image 20261220221658.png]]

- answer : james

## Submit User Flag. Submit the flag located in the dames user's home diretory.

```shell

```


## 6. What is the full path to the binary on this machine that hames can run as root?


```shell
sudo -l
```

![[Pasted image 20261220221751.png]]

- answer : /usr/bin/knife

## Flags

### User Flag

```shell

```

### Root Flag

```shell

```

## Lessons Learned

- <새로 배운 것, 막혔던 부분, 다음에 기억할 것>

## References

- <CVE, 블로그, 문서 링크>
