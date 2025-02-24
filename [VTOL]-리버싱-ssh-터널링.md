
### 리버싱 ssh 터널링

```shell
ssh -R 8069:localhost:22 giromi@giromi.iptime.org -p 8069
              (FCU 정보)          (서버 정보)
```

### 차례대로 명령어
```shell
ssh giromi@iptime.org -p 8069
```

```shell
ssh vtol@localhost -p 8069
```

### 한번에 명령어

```shell
ssh -o ProxyCommand="ssh -W %h:%p giromi@giromi.iptime.org -p 8069" vtol@localhost -p 8069
```