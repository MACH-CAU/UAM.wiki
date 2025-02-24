# Ubuntu 환경에서 학교 wifi 접속하기
![image](https://github.com/Giromi/VTOL/assets/132978941/991c03f1-a9c1-4ee6-bbaf-6b6ee147a873)

`Authentication`을 PEAP(Protected EAP)로 변경한 후 아래의 `NO CA Certificate is required` 체크하기

설정 완료하면 위의 모든 입력 블록이 비활성화될텐데 그 아래 **학교 통합 아이디와 비밀번호 입력**하면 접속 가능





**갤럭시북5프로 와이파이 메뉴 없을 시 시도할 수 있는 방법(다른 삼성 노트북도 참고 가능)**

1. 펌웨어를 다운.(wifi 칩셋 BE201일 때 시도할 것, 다른 칩셋일 시 구글링으로 펌웨어 다운받을 것)
https://git.kernel.org/pub/scm/linux/kernel/git/iwlwifi/linux-firmware.git/tag/?h=iwlwifi-fw-2024-09-03

2. Downloads 폴더에서 다운 받은 펌웨어 tar.gz 파일 압축 해제

3. 터미널에서 다음을 입력(파일 이동 코드)
```shell
cd..
```
터미널에 ls 입력 했을 때 lib 경로가 나올때까지 명령어 실행(보통 2번)

4. lib/firmware/ 디렉토리로 해당하는 파일 옮겨주기

옮겨야 할 파일을 찾기 위해 다음 코드를 입력
```shell
sudo dmesg | grep iwlwifi
```
터미널에 나온 결과값 중 'fail' 혹은 'error'가 뜬 줄에서 필요하다는 파일을 펌웨어 폴더에서 찾은 후 lib/firmware로 옮겨준다. 옮길 때 다음 코드 형식을 따른다.
```shell
sudo cp ~/Downloads/압축 해제 폴더 이름/해당 파일 이름 /lib/firmware/
```

5. 옮긴 후 다음 코드 실행
```shell
sudo apt install net-tools
```

6. 지원하는 커널 버전 확인
https://www.intel.co.kr/content/www/kr/ko/support/articles/000005511/wireless.html
이 문서에 없는 칩셋은 따로 구글링 후 맞는 버전 찾아서 커널 업데이트 할 것(mainline 이용하면 굉장히! 편함. 이 또한 구글링 후 다운받아서 해볼것)

7. reboot후 확인